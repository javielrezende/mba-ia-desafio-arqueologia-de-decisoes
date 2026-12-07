# ADR-008: Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT
**Status:** Accepted
**Data:** 2021-02-17
**relates to:**
- [ADR-009: API REST versionada na URL dentro do monólito, para o app do paciente](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)
- [ADR-014: Schema único com coluna de tenant e escopo global na aplicação](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e Problema

O app do paciente consome a API REST e precisa autenticar o paciente a cada requisição. O login valida e-mail, senha e a clínica, e devolve um token que o app envia como Bearer nas demais rotas. O tenant da requisição é derivado do dono do token, de modo que a autenticação sustenta o isolamento entre clínicas na API.

A decisão foi tomada no Slack em 2021-02-17. Beatriz Nogueira propôs JWT com o pacote tymon/jwt-auth, por familiaridade de um emprego anterior. Juliana Prado objetou que um JWT stateless é difícil de revogar: o paciente perde o celular ou a clínica bloqueia o paciente, e é preciso derrubar o acesso. O problema a resolver era, portanto, a revogação de acesso por dispositivo.

**Needs Input:** por que um token por dispositivo? O Slack fixa "um token por dispositivo" sem detalhar o motivo, por exemplo revogar um aparelho sem derrubar os outros.

## Opções Consideradas

1. **Laravel Sanctum com token opaco guardado no banco** (escolhida).
2. **JWT com o pacote tymon/jwt-auth**, proposta por Beatriz Nogueira.
3. **JWT com contornos** (blacklist em cache ou token curto com refresh), citados como forma de tornar o JWT revogável.

## Decisão

Opção escolhida: Laravel Sanctum, com um token opaco por dispositivo, guardado no banco e enviado como Bearer. Revogar um acesso é apagar a linha do token (Rafael Lima, Slack 2021-02-17 10:27). Os contornos do JWT foram descartados porque "a gente reinventa sessão em cima de jwt". Beatriz concordou por ser solução oficial do Laravel e uma dependência de terceiro a menos (10:28). Rafael Lima fechou a decisão às 10:30, junto com a API REST versionada na URL.

A instalação do pacote veio em 2021-03-02 e o login do paciente por token em 2021-03-04. Nenhum commit de código usa tymon: o nome só aparece no Slack exportado (`c6caa5f`).

## Consequências

### Positivas

- O modelo permite revogar um acesso apagando a linha do token (Rafael, 10:27), que era o requisito levantado para celular perdido e paciente bloqueado. **Needs Input:** existe fluxo de revogação (manual ou pelo banco)? O código não tem rota de logout nem bloqueio de paciente: `routes/api.php` só expõe `POST /auth/token` sem autenticação.
- Uma dependência de terceiro a menos, por ser pacote oficial do Laravel.
- O tenant da API passa a ser o do dono do token: em 2022-07-12 o commit `9356b12` removeu o cabeçalho de clínica e adotou essa regra, e a ata de 2022-05-20 já previa "do token, na API".

### Negativas

- **Needs Input:** houve avaliação do custo de validar o token no banco a cada requisição? As fontes não discutem custos do Sanctum.
- Os tokens não expiram por configuração (expiração nula no HEAD), mesmo depois de a migration de expiração entrar no upgrade do Laravel 10. **Needs Input:** a ausência de expiração foi uma escolha? Nenhuma fonte diz.

## Divergências entre Fontes

- **Onde fica o token e como o tenant é identificado.** O Slack de 2021-02-18 15:20 previa o token no schema da clínica, com o cabeçalho `X-Clinica` e um middleware ajustando o `search_path` antes do Sanctum (implementado em `e75f608`). A ata de 2022-05-20 diz que o tenant vem "do usuário logado (ou do token, na API)". No código, o cabeçalho ficou até `9356b12` (2022-07-12) e hoje o tenant vem do dono do token, com a tabela de tokens no schema `public` (`08fab1a`). Foi adotada a versão do código no HEAD, apoiada na ata, porque descreve o que está em vigor; a do Slack de 2021-02-18 vale só para o período até a migração para schema único. O login ainda recebe o campo de clínica: o `AuthController` define o tenant pelo slug antes de buscar o paciente, e o e-mail do paciente é único só dentro da clínica (`unique(['tenant_id', 'email'])` em `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, de `08fab1a`). Em 2021 Beatriz já dizia que "o paciente loga antes de a gente saber a clínica" (Slack 2021-02-18). **Needs Input:** confirmar que é esse o motivo de manter o campo no schema único; nenhuma fonte o declara.
- **Motivo da escolha.** Só o Slack de 2021-02-17 dá motivo (revogação e dependência oficial); nenhuma outra fonte diverge.
- `docs/ARQUITETURA.md` não registra esta decisão e afirma que pacientes não acessam o sistema, o que não se sustenta diante do app e da API. Foi adotado o código.

## Evidências

**Commits**
- `4381c6b` 2021-03-02 feat(api): instala sanctum
- `e75f608` 2021-03-04 feat(api): login do paciente por token
- `08fab1a` 2022-06-09 feat: tabelas da clínica no schema public com tenant_id
- `9356b12` 2022-07-12 fix(api): tenant identificado pelo dono do token
- `40d1dc9` 2023-07-11 chore: upgrade para laravel 10 e php 8.2

**Arquivos**
- `app/Http/Controllers/Api/V1/AuthController.php`
- `config/sanctum.php`
- `app/Models/Paciente.php`
- `routes/api.php`
- `app/Http/Middleware/IdentificarTenant.php`

**Rastros**
- `contexto/slack/arquitetura.md` (2021-02-17 10:20 a 10:30; 2021-02-18 15:12 e 15:20)
- `contexto/atas/2022-05-20-reuniao-tenancy.md`
- `docs/ARQUITETURA.md` (sem rastro desta decisão)
