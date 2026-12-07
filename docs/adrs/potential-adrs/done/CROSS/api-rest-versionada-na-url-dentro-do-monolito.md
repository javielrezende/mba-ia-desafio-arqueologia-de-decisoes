# ADR Potencial: API REST versionada na URL (`/api/v1`) dentro do monólito, para o app do paciente

**Módulo**: CROSS (origem da análise: módulo API)
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 130)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2021-02-17 (fonte: contexto/slack/arquitetura.md, 2021-02-17 10:30, "fechado: REST, /api/v1, Sanctum com um token por dispositivo")
**Janela da decisão**: 2021-02-17 (Slack, primeiro registro) até 2021-04-06 (`7be0a67`, último commit do conjunto inicial de endpoints). O primeiro commit da API é posterior ao rastro: `4381c6b` (2021-03-02); o prefixo `v1` aparece em `routes/api.php` em `e75f608` (2021-03-04).
**Situação no HEAD**: Vigente (só existe `v1`; o app 3.0 continua nela, Slack 2023-08-01)
**Categoria Step 0**: 4 (protocolo/arquitetura de API). Por isso o arquivo fica em `CROSS`, e não em `API`.

---

## O Que Foi Identificado

O app do paciente (escopo da primeira versão: horários livres, marcar, listar e cancelar agendamentos, Slack 2021-02-17 10:00) consome uma API REST em `/api/v1/...`, hospedada no mesmo monólito Laravel, em `routes/api.php` (Slack 2021-02-17 10:03: "a api mora no mesmo monolito"). A versão fica na URL. No Slack, Beatriz Nogueira justificou: app de loja não força atualização, "tem paciente que vai ficar meses com a versão velha instalada", então o contrato não pode quebrar e, "se mudar muito, vira /api/v2 e a v1 continua viva". Marcos Teixeira sugeriu versão em header; a resposta foi "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url", e Rafael Lima decidiu "vai de URL. simples" (10:16).

Implementação: `4381c6b` (2021-03-02) instalou o Sanctum, `e75f608` (2021-03-04) criou o grupo `Route::prefix('v1')` e o login, depois vieram horários livres (`c1f87bc`, 2021-03-09), agendamentos (`5d1b376`, 2021-03-11), cancelamento (`b267361`, 2021-03-17) e testes (`4f09b9c`, 2021-03-23). Slack 2021-03-24 10:05: "/api/v1 em produção". Nos anos seguintes a v1 só recebeu evolução compatível, citada aqui apenas como histórico (regras de negócio, não decisões): 409 em horário ocupado (`7be0a67`), paginação (`1cd87ff`), dados do profissional e serviço (`5da94bb`), reagendamento (`09c6423`). Em 2023-08-01 o time registrou que o app 3.0 "continua usando /api/v1, não precisou de v2".

## Por Que Isto Pode Merecer um ADR

- **Impacto**: é o contrato externo com um cliente que o time não controla (apps instalados nas lojas); define o estilo (REST), a política de versionamento e o local da API (dentro do monólito).
- **Trade-offs**: a ata do Slack registra o ganho da URL (visível em log, fácil de rotear, no app é a base url) contra a "correção" de header, que foi reconhecida mas preterida. O custo de manter `v1` viva enquanto houver app antigo está implícito, não discutido.
- **Complexidade**: baixa hoje (~10 arquivos); alta para mudar, pois quebrar `v1` afeta pacientes com app antigo.
- **Conhecimento do Time**: quem mexe em `routes/api.php` ou nos controllers `Api/V1` precisa saber que mudanças devem ser compatíveis.
- **Implicações Futuras**: não existe `v2`; não há rastro de política de descontinuação da `v1`. Contexto Temporal: estável há mais de 5 anos.

## Evidências no Codebase

### Arquivos-Chave
- [`routes/api.php`](../../../../../routes/api.php) - grupo `Route::prefix('v1')`, rota pública `POST /auth/token` e rotas protegidas por `auth:sanctum` e `tenant`.
- [`app/Http/Controllers/Api/V1/HorarioController.php`](../../../../../app/Http/Controllers/Api/V1/HorarioController.php) e [`AgendamentoController.php`](../../../../../app/Http/Controllers/Api/V1/AgendamentoController.php) - endpoints da v1.
- [`app/Http/Resources/AgendamentoResource.php`](../../../../../app/Http/Resources/AgendamentoResource.php) - formato de saída do contrato.
- [`tests/Feature/Api/AgendamentosTest.php`](../../../../../tests/Feature/Api/AgendamentosTest.php), [`HorariosTest.php`](../../../../../tests/Feature/Api/HorariosTest.php), [`AuthTokenTest.php`](../../../../../tests/Feature/Api/AuthTokenTest.php) - testes dos endpoints da v1 (`4f09b9c`).

### Evidência de Código
```php
// routes/api.php (HEAD)
Route::prefix('v1')->group(function () {
    Route::post('/auth/token', [AuthController::class, 'store']);
    Route::middleware(['auth:sanctum', 'tenant'])->group(function () {
        Route::get('/horarios', [HorarioController::class, 'index']);
        Route::get('/agendamentos', [AgendamentoController::class, 'index']);
        ...
```

### Análise de Impacto
- Introduzido: `e75f608` (2021-03-04, prefixo `v1`); infraestrutura base em `4381c6b` (2021-03-02).
- Endpoints e testes iniciais: `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11), `b267361` (2021-03-17), `4f09b9c` (2021-03-23).
- Mudaram o contrato, sempre dentro da v1: `7be0a67` (2021-04-06), `1cd87ff` (2021-07-13), `5da94bb` (2021-10-05), `09c6423` (2024-01-16).
- Mudou a identificação de tenant: `9356b12` (2022-07-12), ver Divergências.
- Última mudança em `routes/api.php`: `97ab0bf` (2023-01-10, formatação com Pint) e `40d1dc9` (2023-07-11, upgrade do Laravel; Slack 2023-07-05 10:04: "a api não mudou nada pra fora").
- Substituída ou removida: não. Não há `v2`.
- Afeta: ~10 arquivos de código e o app (fora do repositório).

### Alternativas (observáveis nos rastros)
- Versão em header: sugerida por Marcos Teixeira (Slack 2021-02-17 10:13) e descartada pelas razões acima.
- Back-end em Node com SPA React: descartada em 2019 para o painel (`contexto/atas/2019-04-02-kickoff-tecnico.md`), não para a API.
- GraphQL para o app: aparece só em `docs/ARQUITETURA.md`; não foi discutida no Slack nem implementada.

## Rastros
- `contexto/slack/arquitetura.md`, 2021-02-17 10:00 a 10:30: escopo do app, "a api mora no mesmo monolito, em routes/api.php", REST com versão na URL, versão em header preterida, "fechado: REST, /api/v1, Sanctum com um token por dispositivo".
- `contexto/slack/arquitetura.md`, 2021-02-22 11:00: rascunho do contrato da v1 no Postman. 2021-03-24 10:05: "/api/v1 em produção". 2022-01-19 14:00: link da doc da API no README quebrado (apontava para o workspace antigo do Postman).
- `contexto/slack/arquitetura.md`, 2023-07-05 10:04 e 2023-08-01 14:30: a API não mudou no upgrade; app 3.0 segue em `/api/v1`, sem v2.
- `contexto/atas/2019-04-02-kickoff-tecnico.md`: "Ficaram fora do MVP: app para o paciente"; alternativa Node + React descartada, com o comentário de Rafael Lima de que "pode fazer sentido rever no futuro se houver app ou front mais rico".
- `docs/ARQUITETURA.md` (2019, `fd9a487`, `dd800dc`): "Os pacientes não acessam o sistema" e, em Próximos passos, "App do paciente em React Native, consumindo uma API GraphQL".
- `docs/postmortems/2022-04-12-deploy-travado.md`: o erro 500 atingiu `GET /api/v1/agendamentos` e o fluxo de marcação do app (evidência de uso em produção, não do porquê).

## Divergências entre Fontes
- **Estilo da API**: `docs/ARQUITETURA.md` previa GraphQL para o app; o código e o Slack 2021-02-17 têm REST (`routes/api.php`). `GraphQL` não aparece em nenhum arquivo de código nem commit. O documento de 2019 nunca foi atualizado depois de `dd800dc` (2019-07-03).
- **Quem acessa o sistema**: `docs/ARQUITETURA.md` diz que os pacientes não acessam o sistema; desde `4381c6b` (2021-03-02) acessam pela API.
- **Onde mora a API**: a ata de 2019 descartou "API + front" em projetos separados e Rafael Lima admitiu rever "se houver app". Em 2021 a API foi colocada no mesmo monólito (Slack 2021-02-17 10:03); o Slack não registra se a revisão sugerida em 2019 foi considerada. [NEEDS INPUT: o time chegou a avaliar API em serviço separado em 2021? Nenhum rastro responde.]
- **Identificação do tenant na API**: Slack 2021-02-18 15:20 definiu o cabeçalho `X-Clinica` (middleware `DefinirSchemaTenant`, `e75f608`, e depois `IdentificarTenantPorCabecalho`, `827b1b7`); a ata de 2022-05-20 define "do usuário logado (ou do token, na API)"; o código passou a identificar pelo dono do token em `9356b12` (2022-07-12), 14 dias depois de `827b1b7`. Detalhe tratado no ADR de schema único e em `api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md`.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Respondido em parte: apps de loja não forçam atualização (Slack 2021-02-17 10:10).
- Por que REST e não GraphQL (previsto em `docs/ARQUITETURA.md`)? [NEEDS INPUT: nenhuma fonte compara REST e GraphQL; o Slack parte de REST sem discutir.]
- Qual é a política de depreciação da `v1` e o que justificaria uma `v2`? [NEEDS INPUT: o Slack diz "se mudar muito, vira /api/v2", mas não define "muito" nem prazo para desligar a v1.]
- Que mudanças são compatíveis dentro da v1? [NEEDS INPUT: as adições (409, paginação, reagendamento) entraram sem discussão registrada.]
- Quais são as consequências de longo prazo? [NEEDS INPUT: não há rastro de avaliação de custo de manter a API no monólito.]

## ADRs Potenciais Relacionados
- **relates to** `api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md`: decididas na mesma conversa (Slack 2021-02-17 10:30, "fechado: REST, /api/v1, Sanctum").
- **depends on** `monolito-laravel-blade-sem-frontend-separado.md`: a API roda no monólito (Slack 2021-02-17 10:03); a ata de 2019 deixou a revisão em aberto "se houver app".
- **relates to** `../TENANT/schema-postgres-por-clinica-com-search-path.md` (X-Clinica e `search_path`, Slack 2021-02-18 15:20) e **amended by / relates to** `../TENANT/schema-unico-com-tenant-id-e-escopo-global.md` (tenant pelo token, `9356b12`, ata 2022-05-20).
- **relates to** `postgresql-como-banco-relacional.md` (apenas via tenancy).

## Notas Adicionais
- Funcionalidades da API (paginação, 409, reagendamento, push notification, regras de horários livres) são regra de negócio e não foram avaliadas como ADRs. O PR de push notification (Slack 2021-11-03 15:30) "toca só na api" e não tem commit correspondente em `main`.
- Divisão de módulo: o mapping lista D13 em API, mas por ser categoria 4 do Step 0 o arquivo vive em CROSS.
