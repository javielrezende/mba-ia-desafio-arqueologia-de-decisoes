# ADR Potencial: Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT

**Módulo**: CROSS (origem da análise: módulo API)
**Categoria**: Segurança
**Prioridade**: Documentar Obrigatoriamente (Score: 115)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2021-02-17 (fonte: contexto/slack/arquitetura.md, 2021-02-17 10:30, "fechado: REST, /api/v1, Sanctum com um token por dispositivo")
**Janela da decisão**: 2021-02-17 (Slack, primeiro registro) até 2021-03-04 (`e75f608`, login do paciente por token). `4381c6b` (2021-03-02) instalou o pacote.
**Situação no HEAD**: Vigente (`laravel/sanctum` ^3.3, `Paciente` usa `HasApiTokens`)
**Categoria Step 0**: infraestrutura crítica de domínio (autenticação de usuário final), base 75. Segue a regra de deduplicação do Step 0, por isso fica em `CROSS`. O painel usa sessão (outra decisão, fora deste escopo).

---

## O Que Foi Identificado

O app do paciente se autentica com tokens do Laravel Sanctum: `POST /api/v1/auth/token` valida e-mail, senha e slug da clínica e cria um token por dispositivo (`$paciente->createToken($dados['dispositivo'] ?? 'app')`), devolvido em texto puro uma vez (`Bearer`). As demais rotas usam `auth:sanctum`. O token é opaco e fica na tabela `personal_access_tokens`.

A decisão foi tomada no Slack em 2021-02-17. Beatriz Nogueira propôs JWT com `tymon/jwt-auth`, "que eu usava no meu emprego anterior" (10:20). Juliana Prado objetou: JWT stateless é difícil de revogar ("paciente perde o celular, clínica bloqueia o paciente, como derruba o token?", 10:24). Beatriz sugeriu blacklist em cache ou token curto com refresh; Rafael Lima respondeu "aí a gente reinventa sessão em cima de jwt. o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha" (10:27). Beatriz concordou: "é oficial do laravel, menos uma dependência de terceiro" (10:28). Rafael fechou às 10:30. Não há `tymon` em nenhum commit.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: toda requisição do app passa por `auth:sanctum`; o `tenant_id` vem do dono do token (`IdentificarTenant`), então a autenticação sustenta o isolamento entre clínicas na API.
- **Trade-offs** (dos rastros): ganha revogação imediata e uma dependência oficial a menos; perde a validação sem consulta ao banco (cada requisição lê `personal_access_tokens`, consequência óbvia mas não discutida no Slack).
- **Complexidade**: baixa (3 arquivos centrais); trocar de mecanismo exigiria mudar o app instalado.
- **Conhecimento do Time**: quem mexe na API ou no tenant precisa saber que o tenant é derivado do token.
- **Implicações Futuras**: tokens não expiram por configuração (`'expiration' => null` em `config/sanctum.php`). Contexto Temporal: estável há mais de 5 anos.

## Evidências no Codebase

### Arquivos-Chave
- [`app/Http/Controllers/Api/V1/AuthController.php`](../../../../../app/Http/Controllers/Api/V1/AuthController.php) - login e emissão do token por dispositivo.
- [`config/sanctum.php`](../../../../../config/sanctum.php) - `expiration => null`, guard `web`.
- [`app/Models/Paciente.php`](../../../../../app/Models/Paciente.php) - `use BelongsToTenant, HasApiTokens`.
- [`routes/api.php`](../../../../../routes/api.php) - `auth:sanctum` + `tenant`.
- [`app/Http/Middleware/IdentificarTenant.php`](../../../../../app/Http/Middleware/IdentificarTenant.php) - tenant do `$request->user()`.
- [`composer.json`](../../../../../composer.json) - `laravel/sanctum`.
- [`tests/Feature/Api/AuthTokenTest.php`](../../../../../tests/Feature/Api/AuthTokenTest.php) - testes do login por token (`9356b12`).
- Caminhos removidos, como estavam nos commits: `app/Http/Middleware/DefinirSchemaTenant.php` (`e75f608`) e `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (`827b1b7`).

### Evidência de Código
```php
// app/Http/Controllers/Api/V1/AuthController.php (HEAD)
$token = $paciente->createToken($dados['dispositivo'] ?? 'app');
return response()->json(['token' => $token->plainTextToken, 'tipo' => 'Bearer', ...], 201);
```

### Análise de Impacto
- Introduzido: `4381c6b` (2021-03-02, instala Sanctum, migration de `personal_access_tokens`) e `e75f608` (2021-03-04, login, `senha` do paciente).
- Senha do app cadastrada pelo painel: `7e10085` (2021-04-20).
- Mudou: `08fab1a` (2022-06-09, tabelas no schema `public` com `tenant_id`), `9356b12` (2022-07-12, "tenant identificado pelo dono do token", remove `IdentificarTenantPorCabecalho`), `40d1dc9` (2023-07-11, upgrade Laravel 10: migration `add_expires_at_to_personal_access_tokens_table` e ajuste do `config/sanctum.php`).
- Substituída ou removida: não.
- Afeta: ~6 arquivos; todos os endpoints protegidos da API.

### Alternativas (observáveis nos rastros)
- JWT com `tymon/jwt-auth`: proposta por Beatriz Nogueira, descartada por dificuldade de revogação e por exigir blacklist ou refresh (Slack 2021-02-17 10:20 a 10:28).
- Blacklist em cache ou token curto com refresh: citadas como contornos do JWT e descartadas por "reinventar sessão".

## Rastros
- `contexto/slack/arquitetura.md`, 2021-02-17 10:20 a 10:30: proposta de JWT, objeção de revogação, resposta com Sanctum, fechamento.
- `contexto/slack/arquitetura.md`, 2021-02-18 15:12 e 15:20: onde fica `personal_access_tokens` ("no schema da clínica", app manda o slug no login e o header `X-Clinica`, middleware ajusta o `search_path` antes do Sanctum).
- `contexto/atas/2022-05-20-reuniao-tenancy.md`: o middleware identifica a clínica "do usuário logado (ou do token, na API)"; ação "Ajustar API `/api/v1` e jobs para carregar o tenant (token e payload)", Beatriz Nogueira, 2022-06-10.
- `docs/ARQUITETURA.md`: não tem rastro desta decisão (afirma que pacientes não acessam o sistema).

## Divergências entre Fontes
- **Motivo da escolha**: Slack 2021-02-17 dá revogação (Juliana, Rafael) e "oficial do laravel, menos uma dependência" (Beatriz). Nenhuma outra fonte dá motivo.
- **Onde fica o tenant do token**: Slack 2021-02-18 15:20 (cabeçalho `X-Clinica`, tabela no schema da clínica, `e75f608`) × ata 2022-05-20 (token) × código: `X-Clinica` ficou até `9356b12` (2022-07-12) e hoje o tenant vem do dono do token. O login ainda recebe o campo `clinica`, e `personal_access_tokens` está no schema `public` (`08fab1a`), com migration criada pelo `4381c6b`. [NEEDS INPUT: se o login ainda deveria receber `clinica` no modelo de schema único; nenhuma fonte explica a manutenção do campo.]
- **Expiração**: `config/sanctum.php` tem `expiration => null`, e a migration `2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php` entrou no upgrade `40d1dc9`. Nenhuma fonte diz se a ausência de expiração foi escolha. [NEEDS INPUT]

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Revogação de acesso por dispositivo (perda do celular, bloqueio do paciente pela clínica), Slack 2021-02-17 10:24.
- Por que Sanctum e não JWT? Respondido pelo Slack 2021-02-17 10:24 a 10:28.
- Por que um token por dispositivo? [NEEDS INPUT: o Slack fixa "um token por dispositivo" sem detalhar o motivo (por exemplo, revogar um aparelho sem derrubar os outros).]
- Por que tokens sem expiração? [NEEDS INPUT: sem rastro.]
- Sanctum no modo de tokens de API foi comparado com o modo SPA/cookie ou com Passport? [NEEDS INPUT: nenhuma fonte cita essas alternativas.]
- Quais são as consequências de longo prazo? [NEEDS INPUT: sem rastro de avaliação, por exemplo, carga de leitura da tabela de tokens.]

## ADRs Potenciais Relacionados
- **relates to** `api-rest-versionada-na-url-dentro-do-monolito.md` (mesma conversa, Slack 2021-02-17 10:30).
- **depends on** `../TENANT/schema-unico-com-tenant-id-e-escopo-global.md`: o tenant da API é o do dono do token (`9356b12`, `e75b0d0`, ata 2022-05-20).
- **relates to** `../TENANT/schema-postgres-por-clinica-com-search-path.md`: a decisão original previa token no schema da clínica e `X-Clinica` (Slack 2021-02-18 15:20); superada em `827b1b7`/`9356b12`.

## Notas Adicionais
- Avaliação de Step 0: autenticação é infraestrutura crítica de domínio (app com dados de saúde); por isso base 75, `CROSS`.
- O endpoint de login valida credenciais em `pacientes` e depende da regra de negócio da senha do app (`7e10085`), que não é avaliada aqui.
- Decisão de sessão do painel (Redis, `4e96d46`) é outra decisão, não coberta.
