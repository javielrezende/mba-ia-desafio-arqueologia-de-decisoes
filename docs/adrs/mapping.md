# Mapeamento da Arquitetura do Codebase

> Fase 1 do `adr-analyzer`. Data do mapeamento: 2026-12-06. Fontes: código no HEAD, histórico git (163 commits em `main`: 161 de 2019-04-01 a 2025-11-18, mais 2 de documentação em 2026, `c6caa5f` e `683762f`) e rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Todo hash citado foi conferido com `git cat-file -e`; data e mensagem vêm de `git log`.

## Visão Geral do Projeto

- **Nome**: Horalis
- **Propósito**: SaaS de agendamento para clínicas. Painel web para a recepção e os profissionais, API versionada para o app do paciente e lembretes automáticos de consulta.
- **Tipo**: monólito web (painel em Blade + API REST), multi-tenant (uma base para todas as clínicas).
- **Linguagem / framework**: PHP 8.2, Laravel 10 (`composer.json`: `php ^8.2`, `laravel/framework ^10.10`).
- **Porte**: 196 arquivos versionados; 26 migrations; 22 arquivos de teste.
- **Histórico**: 2019-04-01 (`c5c258b`, projeto inicial em Laravel 5.8) até 2025-11-18 (`989d7cc`). Seis autores de código ao longo do tempo (Rafael Lima, Juliana Prado, Marcos Teixeira, Beatriz Nogueira, Thiago Fonseca, Camila Rocha).

## Stack Tecnológica

| Camada | Tecnologia no HEAD | Evidência |
|--------|--------------------|-----------|
| Linguagem / framework | PHP 8.2, Laravel 10, views Blade, sem build de JS | `composer.json`, `resources/views/`, `92b00f0` |
| Banco | PostgreSQL 16 (compose `postgres:16.15-alpine`), schema único com `tenant_id` | `docker-compose.yml`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| Fila / sessão / cache / lock | Redis 7 (`predis`), driver `redis` para fila, sessão e cache | `.env.example`, `config/queue.php`, `config/session.php`, `config/cache.php` |
| Workers | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` em contêiner próprio; `schedule:work` em outro contêiner | `docker-compose.yml` (serviços `worker`, `scheduler`) |
| Armazenamento de arquivos | S3 (disco `s3`, URL pré-assinada de 10 min); `adobe/s3mock` no compose de dev | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `docker-compose.yml` |
| Autenticação | Sessão (painel, em Redis) e Laravel Sanctum com token opaco por dispositivo (API) | `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php` |
| API | REST, versão na URL (`/api/v1`) no mesmo monólito | `routes/api.php` |
| Criptografia de dados | Cast `encrypted` em `cpf` e `notas_clinicas` + `cpf_hash` (HMAC-SHA256) | `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php` |
| Notificações | `CanalLembrete` com WhatsApp (Cloud API da Meta) e SMS (Twilio), cadeia com fallback | `app/Lembretes/`, `config/lembretes.php` |
| Erros / observabilidade | Sentry (`sentry/sentry-laravel` 4), log em `stderr` | `composer.json`, `.env.example` |
| Servidor web | nginx + PHP-FPM em contêiner | `docker/nginx/default.conf`, `docker/Dockerfile` |
| Formatação | Laravel Pint | `pint.json` |
| Testes | PHPUnit 10 (banco `horalis_test`) | `phpunit.xml`, `tests/` |
| Produção (só em rastros) | AWS: RDS (Postgres), ElastiCache (Redis), S3, duas instâncias da aplicação atrás de balanceador, Sentry | Slack #arquitetura 2021-06-07; `docs/postmortems/2022-04-12-deploy-travado.md`; e-mail DPO 2022-05-03. Não há infra-as-code, pipeline nem k8s no repositório. |

## Notas de Contexto

**Arquivos de Origem** (lidos inteiros): `contexto/LEIA-ME.md`, `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md`, `contexto/slack/geral.md`, `docs/ARQUITETURA.md` (versões `fd9a487` 2019-06-14 e `dd800dc` 2019-07-03), `docs/postmortems/2022-04-12-deploy-travado.md`.

**Principais Insights**:

- Patterns documentados: monólito Laravel/Blade; multi-tenancy por schema (2019) e depois por `tenant_id` com escopo global (2022); fila Redis com job por lembrete; interface `CanalLembrete` com cadeia de fallback; API REST versionada na URL; token opaco (Sanctum).
- Domínio: agendamento de consultas para clínicas (agenda por profissional, bloqueios, pacientes, anexos, lembretes, lista de espera, relatório de faltas).
- O material é incompleto (`contexto/LEIA-ME.md`): há decisões sem discussão registrada. A migração VPS para AWS, por exemplo, aparece só como aviso em #arquitetura 2021-06-07, sem discussão de alternativas.
- Quase todas as mudanças grandes têm um gatilho registrado em rastro: incidente de lembrete duplicado (Slack 2020-02-11), queda de faltas e pedido das clínicas (Slack 2020-03-10), anexo "sumido" com duas instâncias (Slack 2021-08-10), deploy de 5h30 (postmortem 2022-04-14), piloto de WhatsApp (Slack #geral 2023-09-12).

**Divergências** (resumo; detalhes na seção "Divergências entre Rastros e Código"):

- `docs/ARQUITETURA.md` está desatualizado desde 2019 em pelo menos 9 pontos.
- O motivo da unificação do banco aparece de duas formas conflitantes.
- O middleware de tenant da API usou cabeçalho `X-Clinica` por 14 dias (`827b1b7`, 2022-06-28, a `9356b12`, 2022-07-12), contra o que a ata de 2022-05-20 decidiu.

## Módulos do Sistema

### Índice de Módulos

1. **CROSS** - Decisões Transversais: framework, banco, infraestrutura (Redis, S3, hospedagem), contêineres, observabilidade.
2. **TENANT** - Multi-tenancy e Proteção de Dados: isolamento entre clínicas e criptografia de campo.
3. **AGENDA** - Agenda e Cadastros: agendamentos, disponibilidade, bloqueios, pacientes, lista de espera, eventos de status.
4. **LEMBRETES** - Lembretes de Consulta: comando agendado, fila, job, canais (WhatsApp, SMS).
5. **API** - API do App do Paciente: REST `/api/v1`, Sanctum, identificação de tenant pelo token.
6. **ANEXOS** - Anexos de Agendamento: upload, S3, URL temporária.
7. **PAINEL** - Painel Web: Blade, login por sessão, controllers e views da recepção.

### CROSS: Decisões Transversais

**Propósito**: Módulo reservado para decisões que valem para o sistema inteiro: serviços de infraestrutura, framework principal, ORM, protocolo de API e infraestrutura crítica de domínio (as categorias do Step 0).
**Localização**: transversal (manifests, `docker-compose*`, infra-as-code, bootstrap do framework): `composer.json`, `docker-compose.yml`, `docker/`, `config/`, `bootstrap/`, `.env.example`.
**Componentes-Chave**: Laravel 10 (framework e Eloquent como ORM), PostgreSQL, Redis (fila, sessão, cache, lock), S3, contêineres `app`/`nginx`/`worker`/`scheduler`, Sentry.
**Tecnologias**: PHP 8.2, Laravel 10, Postgres 16, Redis 7, S3 (`adobe/s3mock` em dev), nginx 1.27, Docker Compose.
**Dependências**: serviços externos AWS (só em rastros), Twilio, Meta Cloud API, Sentry.
**Patterns**: monólito, 12-factor (config por `.env`, log em stderr), processos de background em contêineres separados.
**Arquivos-Chave**: `docker-compose.yml`, `docker/entrypoint.sh`, `docker/Dockerfile`, `composer.json`, `.env.example`, `config/queue.php`, `config/session.php`, `config/filesystems.php`.
**Escopo**: Grande, transversal (~35 arquivos de config, infra e bootstrap). Analisado junto com qualquer módulo; ver "Decisões transversais e deduplicação" na Fase 2.
**Decisões candidatas aqui**: D01, D02, D03, D04, D09 (parte Redis), D16 (S3), D18 (sessão em Redis).

### TENANT: Multi-tenancy e Proteção de Dados

**Propósito**: Isolar os dados de cada clínica e proteger dados sensíveis (LGPD).
**Localização**: `app/Tenancy/*`, `app/Criptografia/*`, `app/Http/Middleware/IdentificarTenant.php`, `app/Models/Tenant.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_0*`, `tests/Feature/Tenancy/*`, `tests/Feature/CriptografiaTest.php`.
**Componentes-Chave**: trait `BelongsToTenant`, `TenantScope` (escopo global), `TenantContext`, middleware `tenant`, cast `encrypted`, `HashCpf` (HMAC-SHA256), testes de isolamento.
**Tecnologias**: Eloquent global scopes, `encrypted` cast do Laravel, PostgreSQL.
**Dependências**: Internas: todos os models com `tenant_id`, API, LEMBRETES (o job carrega o tenant). Externas: nenhuma.
**Patterns**: shared schema multi-tenancy com coluna discriminadora; row filter na aplicação; field-level encryption + blind index (hash com chave).
**Arquivos-Chave**: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Criptografia/HashCpf.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
**Escopo**: Pequeno-Médio (~12 arquivos próprios, mas todos os models dependem dele).
**Decisões candidatas aqui**: D05 (substituída), D06, D07.

### AGENDA: Agenda e Cadastros

**Propósito**: Regras de agenda (disponibilidade, bloqueios, conflitos), cadastros de pacientes/profissionais/serviços, lista de espera.
**Localização**: `app/Agenda/*`, `app/Models/*`, `app/Events/*`, `app/Listeners/*`, `config/feriados.php`.
**Componentes-Chave**: `Disponibilidade` (serviço extraído em 2025), `Agendamento`, `Bloqueio`, `ListaEspera`, evento `AgendamentoStatusAlterado` e listeners.
**Tecnologias**: Eloquent, eventos do Laravel.
**Dependências**: TENANT, LEMBRETES (status), API (horários livres reutilizam `Disponibilidade`).
**Patterns**: serviço de domínio (`Disponibilidade`), eventos/listeners.
**Arquivos-Chave**: `app/Agenda/Disponibilidade.php`, `app/Models/Agendamento.php`, `app/Listeners/AvisarListaEspera.php`.
**Escopo**: Médio (~25 arquivos). Predominantemente regra de negócio (Red Flag 2); pouca decisão arquitetural própria.
**Decisões candidatas aqui**: N03 (serviço de disponibilidade) e N05 (evento de status), ambas fracas.

### LEMBRETES: Lembretes de Consulta

**Propósito**: Enviar lembretes de consulta ao paciente de forma confiável, com canal configurável.
**Localização**: `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/*`, `config/lembretes.php`, `tests/Feature/Lembretes/*`, `tests/Unit/CanalComFallbackTest.php`.
**Componentes-Chave**: comando `lembretes:enfileirar` (a cada 10 min, `withoutOverlapping`), lock em cache por agendamento, job na fila `notificacoes` (`$tries=3`, `$timeout=30`, `$backoff=[30,120,300]`), `CanalLembrete`, `CanalComFallback`, `FabricaDeCanais`, `WhatsAppCloud`, `SmsTwilio`, `LogCanal`.
**Tecnologias**: Laravel scheduler e queue (Redis), Twilio, WhatsApp Cloud API (Guzzle).
**Dependências**: Internas: TENANT (fuso e `tenant_id`), AGENDA. Externas: Twilio, Meta.
**Patterns**: producer/consumer com fila; strategy + chain of responsibility (fallback); idempotência por lock de cache.
**Arquivos-Chave**: ver acima.
**Escopo**: Médio (~16 arquivos).
**Decisões candidatas aqui**: D08, D09, D10, D11, D12, N01, N02.

### API: API do App do Paciente

**Propósito**: Contrato estável para o app mobile (horários livres, marcar, listar e cancelar agendamentos).
**Localização**: `routes/api.php`, `app/Http/Controllers/Api/V1/*`, `app/Http/Resources/*`, `config/sanctum.php`, `tests/Feature/Api/*`.
**Componentes-Chave**: `AuthController` (token por dispositivo), `HorarioController`, `AgendamentoController`, `AgendamentoResource`.
**Tecnologias**: Laravel Sanctum, REST.
**Dependências**: TENANT (middleware `tenant`), AGENDA (`Disponibilidade`).
**Patterns**: REST versionado na URL, token opaco revogável, API Resources.
**Arquivos-Chave**: `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php`.
**Escopo**: Pequeno (~10 arquivos); o app em si não está no repositório.
**Decisões candidatas aqui**: D13, D14.

### ANEXOS: Anexos de Agendamento

**Propósito**: Guardar exames e documentos enviados pela recepção, com acesso controlado.
**Localização**: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `app/Models/Anexo.php`, `config/filesystems.php`, `tests/Feature/Painel/AnexoTest.php`.
**Componentes-Chave**: `ArmazenamentoAnexos` (disco `s3`, caminho `tenants/{id}/agendamentos/{id}/{uuid}.ext`, `temporaryUrl` de 10 min).
**Tecnologias**: Flysystem S3 (`league/flysystem-aws-s3-v3`), `adobe/s3mock` em dev.
**Dependências**: TENANT, CROSS (S3).
**Patterns**: object storage com URL pré-assinada; arquivo nunca público.
**Escopo**: Pequeno (~6 arquivos).
**Decisões candidatas aqui**: D15 (substituída), D16.

### PAINEL: Painel Web

**Propósito**: Telas da recepção e dos profissionais renderizadas no servidor.
**Localização**: `app/Http/Controllers/*` (exceto `Api/`), `resources/views/*`, `public/css/painel.css`, `routes/web.php`.
**Componentes-Chave**: layout `painel.blade.php`, controllers de agenda, agendamento, paciente, profissional, lista de espera, login por sessão.
**Tecnologias**: Blade, CSS próprio, sessão em Redis.
**Dependências**: AGENDA, TENANT, ANEXOS.
**Patterns**: MVC server-rendered; sem build de front-end.
**Escopo**: Médio (~25 arquivos: 11 controllers, 8 pastas de views).
**Decisões candidatas aqui**: D01 (Blade sem front separado), D17/D18 (sessão).

## Aspectos Transversais (Cross-Cutting Concerns)

- **Infraestrutura**: contêineres `app`, `nginx`, `worker`, `scheduler`, `postgres`, `redis`, `s3` (compose de dev); produção em AWS segundo rastros (RDS, ElastiCache, S3, balanceador). O compose usa `adobe/s3mock` como emulador de S3: o emulador é evidência da decisão de usar S3, não ferramenta descartável.
- **Autenticação**: sessão no painel; Sanctum na API.
- **Camada de dados**: Eloquent, PostgreSQL, schema único com `tenant_id` (até 2022-06-28, um schema por clínica).
- **Camada de API**: REST `/api/v1`.
- **Integrações**: Twilio (SMS), WhatsApp Cloud API, S3, Sentry.
- **Segurança/LGPD**: criptografia de campo, `cpf_hash`, testes de isolamento entre clínicas, URL pré-assinada de curta duração.

## Linha do Tempo de Decisões Candidatas

Legenda de situação no HEAD: **Vigente**, **Substituída** (outra decisão ocupa o lugar; o código antigo foi removido), **Revertida** (desfeita por commit de revert), **Emendada** (continua valendo, com ajuste posterior). "Primeiro registro" é o mais antigo entre rastro e commit; quando o commit vem antes do rastro, os dois são citados e a diferença é anotada. Datas no formato AAAA-MM-DD.

### Decisões principais (candidatas a ADR)

| ID | Decisão | Primeiro registro | Commits que implementam | Situação no HEAD |
|----|---------|-------------------|-------------------------|------------------|
| D01 | Monólito Laravel com telas em Blade, sem front-end separado | Commit `c5c258b` (2019-04-01); rastro `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02), seção 2, com alternativa Node + React descartada | `c5c258b` (2019-04-01, projeto Laravel 5.8), `92b00f0` (2019-04-01, remove skeleton de front), `5a498bb` (2019-04-04, layout Blade). Upgrades da mesma decisão: `5f57d55` (2019-12-10, Laravel 6), `2069974` (2021-01-12, Laravel 8), `9cae2ef` (2022-09-13, Laravel 9), `40d1dc9` (2023-07-11, Laravel 10) | **Vigente** |
| D02 | PostgreSQL como banco relacional | `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02), seção 2 ("Banco: Postgres"); commit `c5c258b` (2019-04-01, compose com `postgres:11`) | `c5c258b` (2019-04-01); versões: `ea99585` (2022-01-18, 13), `3962b4f` (2023-04-11, 15), `c83bd4a` (2024-05-14, 16) | **Vigente** (hoje 16; em produção RDS segundo `docs/postmortems/2022-04-12-deploy-travado.md`) |
| D03 | Hospedagem em uma VPS única (nginx, PHP-FPM, Postgres e cron no mesmo servidor), deploy por `scripts/deploy.sh` | `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02), "Hospedagem: uma VPS"; `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14), seção Infraestrutura | `48fa4b5` (2019-06-25, `scripts/deploy.sh` e `scripts/crontab`), `e4cf1d5` (2020-02-12, supervisor do worker) | **Substituída** por D04. Removida em `cad4e26` (2021-06-08, "remove script de deploy da vps") |
| D04 | Migração da VPS para AWS (RDS, ElastiCache, aplicação atrás de balanceador, worker em contêiner). Precisão: o Slack 2021-06-07 diz só "RDS, ElastiCache, aplicação e worker rodando lá"; a segunda instância da aplicação só entrou em 2021-08-09 e foi retirada no dia seguinte, voltando em 2021-08-18 com D16/D18 (Slack #arquitetura 2021-08-10 e 2021-08-18) | `contexto/slack/arquitetura.md` 2021-06-07 09:35 ("a migração da VPS pra AWS terminou na sexta"). Anterior no git: `69b2887` (2021-05-11, "rodar atrás do load balancer") | `69b2887` (2021-05-11, `TrustProxies` e log em stderr), `cad4e26` (2021-06-08), `d93c79b` (2021-06-15, scheduler em contêiner próprio), `3f8c39d` (2021-06-22, rota de health check). Sem infra-as-code no repositório | **Vigente** (RDS, ElastiCache e balanceador só em rastros: Slack 2021-06-07, postmortem 2022-04-14, e-mail DPO 2022-05-03). Sem discussão registrada de motivo ou alternativas |
| D05 | Isolamento por clínica com um schema Postgres por clínica (`clinica_<slug>`) e `search_path` no middleware | `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02), seção 3, alternativa `clinica_id` descartada por risco de vazamento (orientação do advogado) | `3b304c1` (2019-05-06, wip tenancy), `7a4da6a` (2019-05-08, schema por clínica e `search_path`), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `6d40f5d` (2019-11-05), `827eee1` (2020-12-02), `d2bbdab` (2022-04-20, tempo por schema, ação do postmortem) | **Substituída** por D06. Removida em `827b1b7` (2022-06-28, "remove schema por clínica"). Gatilho: `docs/postmortems/2022-04-12-deploy-travado.md` (`a3612e0`, 2022-04-14) |
| D06 | Schema único com coluna `tenant_id` e escopo global na aplicação (trait `BelongsToTenant`), migration única | `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20), opção (d), com (a) migração paralela, (b) banco por clínica e (c) RLS descartadas | `396964c` (2022-06-07, escopo global), `e75b0d0` (2022-06-08, middleware `IdentificarTenant`), `08fab1a` (2022-06-09, `tenant_id` e tabelas no schema `public`), `f60eb60` (2022-06-14, comando de cópia dos dados), `f61f605` (2022-06-21, testes de isolamento), `827b1b7` (2022-06-28, remoção do schema por clínica), `9356b12` (2022-07-12, tenant pelo dono do token), `d7a7363` (2022-08-09, remove comandos já executados), `e5cb391` (2024-09-10, teste do middleware) | **Vigente**. Substitui D05; depende de D07 (condição da ata) |
| D07 | Criptografia de campo (`cpf` e `notas_clinicas`, cast `encrypted`) e `cpf_hash` (HMAC-SHA256 com chave própria) para busca por CPF | `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03, orientação da DPO; aceite de Rafael em 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração" | `1be1d22` (2022-05-10, criptografia de cpf e notas), `98ff77d` (2022-05-12, busca por cpf com hash), `1896d92` (2022-05-17, comando para criptografar dados existentes), `0b019de` (2022-05-24, testes) | **Vigente**. Pré-condição de D06 |
| D08 | Lembrete por comando agendado no cron (a cada 10 min), envio síncrono dentro do comando | `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02), "Lembretes: comando agendado no cron"; `contexto/slack/arquitetura.md` 2019-06-03 ("por enquanto síncrono mesmo, são 3 clínicas") | `2187466` (2019-06-04, `lembretes:enviar`), `4115d91` (2019-07-05, ignora cancelados), `136dc02` (2019-09-18, testes) | **Substituída** por D09 em `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`). Gatilho: Slack 2020-02-11 (lembrete duplicado, execução de 14 min) |
| D09 | Fila Redis com worker dedicado, um job por lembrete (`EnviarLembreteAgendamento`, fila `notificacoes`), lock em cache contra duplicidade e `withoutOverlapping` | `contexto/slack/arquitetura.md` 2020-02-12 10:25 ("fechado: redis + worker dedicado"), com alternativas `database` e SQS descartadas | `e4cf1d5` (2020-02-12, Redis e worker no compose), `2fb26b9` (2020-02-13, job), `d79772d` (2020-02-17, enfileirar), `6252025` (2020-02-19, failed jobs), `8142e75` (2020-02-27, evita duplicado), `83763e2` (2024-03-12, timeout, tries e backoff) | **Vigente** (emendada por N02, `83763e2`). Substitui D08; Redis é a base de D18 |
| D10 | E-mail como canal de lembrete (SMTP) | `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02), "lembrete ... por e-mail"; commit `2187466` (2019-06-04) | `2187466` (2019-06-04, `Mail/LembreteConsulta`), `850b301` (2020-03-10, `EmailCanal` como implementação da interface) | **Substituída** por SMS (Slack 2020-03-10: "ficar só no e-mail não resolve as faltas") e depois WhatsApp (D12). Código removido em `5b4aca3` (2023-12-05, "remove canal de e-mail dos lembretes"), sem rastro do motivo |
| D11 | Interface `CanalLembrete` (canal plugável) e SMS via Twilio como canal | `contexto/slack/arquitetura.md` 2020-03-10 10:24 ("o job não chama o Twilio direto"; um canal para todos, configurado no `.env`) | `850b301` (2020-03-10, interface), `8aad430` (2020-03-12, `SmsTwilio`), `ecca671` (2020-03-16, config no env), `4c4d6a8` (2020-05-06, testes), `8e6ba6a` (2020-07-08, canal log), `13eb367` (2020-09-09, telefone sem DDD) | **Vigente** (interface), **Emendada** por D12: SMS deixou de ser o canal principal e virou fallback |
| D12 | WhatsApp (Cloud API da Meta, direto, sem BSP) como canal principal, SMS como fallback, com opt-in do paciente (`aceita_whatsapp`) | `contexto/slack/geral.md` 2023-09-12 10:00 (anúncio, números do piloto 18% para 11% de faltas); commit anterior `174d1ba` (2023-09-05) | `174d1ba` (2023-09-05, canal WhatsApp), `e1dc55f` (2023-09-06, opt-in), `16d93d2` (2023-09-12, cadeia com fallback), `0e38e8f` (2023-09-19, teste do fallback), `5b4aca3` (2023-12-05) | **Vigente**. Emenda D11 |
| D13 | API REST versionada na URL (`/api/v1`) dentro do monólito, para o app do paciente | `contexto/slack/arquitetura.md` 2021-02-17 10:30 ("fechado: REST, /api/v1, Sanctum com um token por dispositivo"); versão em header descartada | `c1f87bc` (2021-03-09, horários livres), `5d1b376` (2021-03-11, agendamentos), `b267361` (2021-03-17, cancelamento), `4f09b9c` (2021-03-23, testes), `7be0a67` (2021-04-06, 409 em conflito), `1cd87ff` (2021-07-13, paginação), `09c6423` (2024-01-16, reagendamento). Slack 2023-08-01: app 3.0 segue em v1 | **Vigente** (sem v2) |
| D14 | Laravel Sanctum, token opaco por dispositivo, em vez de JWT (`tymon/jwt-auth`) | `contexto/slack/arquitetura.md` 2021-02-17 10:27 a 10:30 | `4381c6b` (2021-03-02, instala Sanctum), `e75f608` (2021-03-04, login por token), `7e10085` (2021-04-20, senha do app na ficha), `9356b12` (2022-07-12, tenant identificado pelo dono do token, no lugar do cabeçalho `X-Clinica`) | **Vigente** |
| D15 | Anexos no disco local do servidor (`storage/app/anexos`), download pelo Laravel | `33e9bfb` (2019-06-07, upload de anexos); `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14), seção Anexos | `33e9bfb` (2019-06-07) | **Substituída** por D16. Gatilho: Slack 2021-08-10 (segunda instância, anexo dava 404). Arquivos locais apagados em 2021-08-19 (Slack) |
| D16 | Anexos no S3 com URL pré-assinada de curta duração (`temporaryUrl`), arquivo nunca público | `contexto/slack/arquitetura.md` 2021-08-10 11:05 | `72295a3` (2021-08-10, disco s3 e serviço local no compose, hoje `adobe/s3mock`), `1eec607` (2021-08-11, `ArmazenamentoAnexos`), `220dd2e` (2021-08-12, comando de migração dos anexos), `6ac7756` (2021-08-24), `e1f518b` (2021-09-14), `d7a7363` (2022-08-09, remove comando), `23ac85a` (2025-07-08, troca de minio por `adobe/s3mock` e bucket criado na subida) | **Vigente**. Substitui D15 |
| D17 | Sessão do painel em arquivo (`storage/framework/sessions`), padrão do Laravel | `c5c258b` (2019-04-01, `config/session.php` padrão); `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14), seção Autenticação. Não houve discussão registrada, é o padrão do framework | `c5c258b` (2019-04-01) | **Substituída** por D18 em `4e96d46` (2021-08-17) |
| D18 | Sessão (e cache) no Redis, para permitir mais de uma instância da aplicação | `contexto/slack/arquitetura.md` 2021-08-10 11:06 ("sessão vai pro Redis, que a gente já tem no ElastiCache") | `4e96d46` (2021-08-17, `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis`) | **Vigente**. Substitui D17; depende de D04 e D09 (Redis já existente) |
| D19 | Busca de pacientes com Laravel Scout + Meilisearch (prova de conceito de 2 semanas) | `contexto/slack/geral.md` 2023-05-09 11:10 ("é teste. duas semanas e a gente decide") | `a08461f` (2023-05-16, busca com Scout), `0494bd3` (2023-05-16, meilisearch no compose), `8629f57` (2023-05-18, indexa pacientes) | **Revertida** em 2023-06-06 pelos três reverts `a9de541`, `307e564` e `c99efbb`; Slack 2023-06-06 10:30 ("não compensou"). Na revisão de 2026-12-24 foi descartada como ADR por falhar em Estável (N35 em `candidatos-descartados.md`) |

### Candidatas fracas ou que não parecem matéria de ADR

| ID | Item | Evidência | Parece ADR? |
|----|------|-----------|-------------|
| N01 | Correção do fuso dos lembretes ("agora" calculado em PHP no fuso da clínica) | `contexto/slack/geral.md` 2022-11-08 21:52 a 23:41; commit `81c9949` (2022-11-08). Origem do bug: reescrita do comando em `827b1b7` (2022-06-28), que usou `now()` do Postgres em UTC | Não. É correção de bug em 2 arquivos (Red Flag 4). O aprendizado vai em Notas Adicionais de D09 e D06. Detalhe: `e3b2252` (2025-01-21) adicionou `Tenant::agora()` |
| N02 | Timeout, tries e backoff do job de lembrete (`$timeout=30`, `$tries=3`, `$backoff=[30,120,300]`; worker `--tries=3 --timeout=60`; `retry_after` 90) | `contexto/slack/arquitetura.md` 2024-03-12 09:50 a 10:01; commit `83763e2` (2024-03-12) | Não separado. Parte da estratégia de resiliência da fila (Red Flag 5): consolidar em D09 |
| N03 | Extração do serviço de disponibilidade (`app/Agenda/Disponibilidade.php`) | `e3b2252` (2025-01-21), `a09664a` (2025-01-23, testes), `8cd4f7d` (2025-02-18, API passa a usar o serviço). Nenhum rastro em `contexto/` | Provavelmente não: refatoração interna com 3 pontos de uso e sem motivo registrado. Falha em "Evidente". Se entrar, marcar `[NEEDS INPUT]` para motivo e alternativas |
| N04 | Mailhog no compose de dev | `c5c258b` (2019-04-01); `docs/ARQUITETURA.md`, seção Infraestrutura; removido em `9ca4b39` (2024-06-11) | Não. Ferramenta só de desenvolvimento (captura de e-mail), sem decisão estrutural |
| N05 | Evento `AgendamentoStatusAlterado` com listeners (log e lista de espera) | `8aad4ed` (2022-10-04), `9c5c3ab` (2022-10-06), `3f24942` (2023-11-14). Sem rastro | Não: localizado (3 arquivos) e ligado a regra de negócio da lista de espera (Red Flags 2 e 4) |
| N06 | Sentry para erros | `2bc64ae` (2019-09-10), `4e03756` (2024-09-24). Citado no postmortem e no Slack 2022-04-12 como detector do incidente | Indefinido. Serviço externo em produção, mas sem rastro do porquê nem alternativas. Avaliar na Fase 2; provável `consider` ou descartada com `[NEEDS INPUT]` |
| N07 | Upgrades de Laravel/PHP (6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Não. Manutenção da D01 |
| N08 | php-cs-fixer trocado por Pint | `d747518` (2019-04-25), `d179407` (2023-01-10), `97ab0bf` (2023-01-10); Slack #geral 2023-01-10 | Não. Ferramenta de estilo, reversível em dias |
| N09 | Fixar tags de imagem no compose; banco de testes `horalis_test`; entrypoint que aguarda o Postgres | `989d7cc` (2025-11-18), `5bedfc9` (2025-10-14), `eff7ee9` (2025-03-11) | Não. Detalhes de ambiente de dev |
| N10 | Rota de health check; log em stderr; log diário | `3f8c39d` (2021-06-22), `69b2887` (2021-05-11), `abd9fdd` (2019-08-20) | Não separado: consequência de D04 |
| N11 | Fuso e idioma padrão (America/Sao_Paulo, pt_BR) | `9657955` (2019-04-03) | Não. Configuração (Red Flag 3) |
| N12 | Funcionalidades de negócio: teleconsulta, lista de espera, feriados, bloqueios, convênio, relatório de faltas, status faltou/realizado | `e28ebbc`, `7af58ab`, `20ed8e7`, `594b7f2`, `bc6e413`, `c9c0c54`, `fc66a73` | Não. Regras de negócio (Red Flag 2) |
| N13 | Alternativas rejeitadas de D06: migração paralela por schema, banco por clínica, Row Level Security | `contexto/atas/2022-05-20-reuniao-tenancy.md`, opções (a), (b), (c) | Não separadas. Entram como alternativas em D06 (RLS pode ser revisitada, segundo a ata) |
| N14 | "App do paciente em React Native com API GraphQL" e "microsserviço de agenda em 2020" | `docs/ARQUITETURA.md`, seção Próximos passos (`fd9a487`, 2019-06-14). Nenhuma ocorrência no código nem em commits (`GraphQL` só aparece em `docs/ARQUITETURA.md`) | Não. Proposta nunca executada; a API real é REST (D13). Registrar só como divergência |
| N15 | Processo: `main` protegida e revisão de código, congelamento de deploy na sexta e fim de ano, janela de deploy fora do horário comercial | ata 2019-04-02, seção 2; Slack 2020-02-14 e 2022-12-15; postmortem 2022-04-14 (ações) | Não. Prática de equipe, sem estrutura no sistema |
| N16 | `composer.lock` passa a ser versionado | Slack #arquitetura 2023-07-05 10:05; `40d1dc9` (2023-07-11) | Não. Detalhe de build |

### Contagem

- Decisões principais: **19** (D01 a D19).
- **Vigentes: 12** (D01, D02, D04, D06, D07, D09, D11 emendada por D12, D12, D13, D14, D16, D18).
- **Substituídas: 6** (D03, D05, D08, D10, D15, D17).
- **Revertidas: 1** (D19).
- Candidatas fracas ou descartadas já avaliadas: 16 (N01 a N16), das quais 1 indefinida (N06) e 1 provável não-ADR a confirmar (N03).

### Sugestão de consolidação para ficar entre 8 e 16 ADRs

19 candidatas passam do teto. Sem juntar decisões distintas, a sugestão é:

- D15 (disco local) entra como contexto e "estado anterior" de D16 (S3), pois o ADR de D16 já registra o gatilho e o que foi substituído. O mesmo vale para D17 em D18.
- D10 (e-mail) entra como estado anterior de D11 (interface de canal e SMS), onde a troca de canal foi decidida (Slack 2020-03-10).
- Sobram 16: D01, D02, D03, D04, D05, D06, D07, D08, D09, D11, D12, D13, D14, D16, D18, D19. Revisão de 2026-12-24: D19 (teste revertido) foi descartada por falhar em Estável, e ficaram 15 ADRs.
- D02 (PostgreSQL) é Step 0 (infraestrutura) e vai para `CROSS`. D15, D17 e D10 permanecem citadas como "substituída/anterior" nas ADRs que as substituem. Se o conjunto passar do limite, D02 e D04 são as primeiras a considerar para fusão com D01/D03, mas são decisões distintas.

### Relações entre candidatas (para `## ADRs Potenciais Relacionados`)

| De | Tipo | Para | Evidência |
|----|------|------|-----------|
| D04 | supersedes | D03 | `cad4e26` (2021-06-08); Slack 2021-06-07 |
| D06 | supersedes | D05 | `827b1b7` (2022-06-28); ata 2022-05-20 |
| D06 | depends on | D07 | ata 2022-05-20 "Condição para a migração"; e-mail DPO 2022-05-03 |
| D09 | supersedes | D08 | `d79772d` (2020-02-17); Slack 2020-02-11/12 |
| D11 | supersedes (estado anterior, e-mail) | D10 | Slack 2020-03-10; `5b4aca3` (2023-12-05) |
| D12 | amends | D11 | Slack #geral 2023-09-12; `16d93d2` (2023-09-12) |
| D12 | depends on | D09 | job e fila existentes ("quase não mexemos no job", Slack 2023-09-12) |
| D16 | supersedes | D15 | Slack 2021-08-10; `1eec607` (2021-08-11) |
| D18 | supersedes | D17 | Slack 2021-08-10; `4e96d46` (2021-08-17) |
| D18 | depends on | D04 | "Redis que a gente já tem no ElastiCache" (Slack 2021-08-10) |
| D09 | depends on | D04 / Redis | Redis no compose `e4cf1d5` (2020-02-12); ElastiCache em D04 |
| D14 | relates to | D13 | mesma conversa, Slack 2021-02-17 |
| D14 | amended by | D06 | `9356b12` (2022-07-12): tenant pelo dono do token em vez de `X-Clinica` |
| D13 | relates to | D01 | "a api mora no mesmo monolito" (Slack 2021-02-17); a ata de 2019 previa rever a stack se houvesse app |
| D19 | relates to | D02 | busca de pacientes no próprio banco; Slack 2023-06-06 ("a busca de hoje no banco dá conta") |
| D07 | relates to | D06 | mesmo conjunto (LGPD); ata 2019-04-02 já justificava o isolamento por LGPD (D05) |

## Divergências entre Rastros e Código

1. **Motivo da unificação do banco (D06)**. `contexto/atas/2022-05-20-reuniao-tenancy.md`: o motivo foi o deploy (tempo de migration e estado misto); a economia de RDS citada por Thiago "**não foi motivo da escolha**" e Rafael "pediu para não vender a mudança internamente como economia". `contexto/slack/geral.md` 2023-10-17 15:00: Helena escreve que "a unificação do banco foi pra economizar no RDS" e Thiago responde "a conta caiu bastante depois disso". O postmortem (`docs/postmortems/2022-04-12-deploy-travado.md`) sustenta a versão da ata. A fonte mais próxima da decisão e do incidente é a ata; a fala de 2023 vem de quem não participou da reunião, e o efeito de custo é um efeito colateral confirmado por Thiago, não o motivo.
2. **`docs/ARQUITETURA.md` desatualizado desde 2019** (última edição `dd800dc`, 2019-07-03). No HEAD não valem mais: (a) schema por clínica e `tenants:migrate` (D05, removido em `827b1b7`); (b) lembrete por e-mail, síncrono, `lembretes:enviar` (D08/D10, `d79772d`, `5b4aca3`); (c) VPS única e `scripts/deploy.sh` (D03, `cad4e26`); (d) anexos em disco local (D15, `1eec607`); (e) sessão em arquivo (D17, `4e96d46`); (f) Mailhog no compose (`9ca4b39`); (g) "os pacientes não acessam o sistema": existe a API `/api/v1` desde 2021-03 (D13); (h) "App do paciente em React Native consumindo uma API GraphQL": a API é REST e `GraphQL` não aparece em código algum; (i) "separar a agenda num microsserviço em 2020": nunca ocorreu, a agenda segue no monólito e só ganhou a classe `app/Agenda/Disponibilidade.php` (`e3b2252`, 2025-01-21); (j) Laravel 5.8 (hoje 10). Os papéis do documento ("admin, recepção e profissional") batem com o código: `app/Models/User.php` define `PAPEL_ADMIN`, `PAPEL_RECEPCAO` e `PAPEL_PROFISSIONAL`, e os seeders criam usuários com os três (não é divergência).
3. **Quem identifica o tenant na API**. A ata de 2022-05-20 define que o middleware identifica a clínica "do usuário logado (ou do token, na API)". A implementação inicial (`827b1b7`, 2022-06-28) usava o cabeçalho `X-Clinica` (`IdentificarTenantPorCabecalho`, herdado do Slack 2021-02-18); só em `9356b12` (2022-07-12) passou a ser "o dono do token". O código ficou 14 dias diferente da ata. O login (`AuthController`) ainda recebe o campo `clinica`.
4. **Onde o bug de fuso nasceu**. Slack #geral 2022-11-08 21:55 diz que veio da "reescrita do comando na unificação, em junho". Confirmado pelo diff de `827b1b7` (2022-06-28), que troca o loop por tenant por `whereRaw("inicio between now() and ...")`. A correção está em `81c9949` (2022-11-08). `docs/ARQUITETURA.md` não menciona fuso.
5. **Emulador de S3 em dev**. Slack 2021-08-10 11:12 cita "minio no compose de dev", e `72295a3` (2021-08-10) usa `minio/minio`. No HEAD é `adobe/s3mock:4.7.0` (`23ac85a`, 2025-07-08), cuja mensagem fala só em "bucket criado na subida do s3 local" e não menciona a troca nem o motivo `[NEEDS INPUT]`. Em ambos os casos o emulador representa o S3 real de produção.
6. **Migração para AWS sem discussão**. Slack 2021-06-07 trata a migração como fato consumado ("terminou na sexta"). O repositório tem só consequências: `69b2887`, `cad4e26`, `d93c79b`, `3f8c39d`. RDS, ElastiCache e balanceador aparecem apenas em rastros (Slack, postmortem, e-mail da DPO), não em código ou IaC. Em 2020-02-12 Rafael havia dito "não vou abrir conta na aws só pra ter fila" (Slack), e o motivo da mudança de posição não está registrado `[NEEDS INPUT]`.
7. **Pipeline de deploy**. O postmortem fala em "o deploy é feito pela pipeline" e em duas instâncias atrás de balanceador; o repositório não tem CI/CD (`.github/` não existe) nem definição das instâncias. Fica como `[NEEDS INPUT]`.
8. **E-mail como canal**. O código do canal foi removido em `5b4aca3` (2023-12-05) sem mensagem de motivo e sem menção em #arquitetura ou #geral. O SMS já substituíra o e-mail em 2020 (Slack 2020-03-10), mas `EmailCanal` ficou no código por quase quatro anos. Segundo `.env.example`, `MAIL_MAILER=log` e `config/mail.php` permanecem.
9. **Datas de primeiro registro anteriores aos rastros**. `c5c258b` (2019-04-01) precede a ata de 2019-04-02 que "decide" o monólito, o Postgres e a VPS; `33e9bfb` (2019-06-07) precede `docs/ARQUITETURA.md` (2019-06-14); `174d1ba` (2023-09-05) precede o anúncio de 2023-09-12. Para a "Data da Decisão", vale a data do rastro onde a decisão foi tomada; sem rastro, a do primeiro commit.
10. **Rastro cobre pouco depois de 2024-06**. Rafael (2024-06-28) e Juliana (2023-12-19) saíram; a partir daí o canal tem poucas decisões. Mudanças como N03 (serviço de disponibilidade, 2025) não têm rastro algum.

## Módulos Pendentes de Análise (Fase 2)

Ordem sugerida: `CROSS` (D01, D02, D03, D04, D18, D16 parte S3), `TENANT` (D05, D06, D07), `LEMBRETES` (D08 a D12, D19 fica em CROSS ou AGENDA/PAINEL por ser busca de pacientes), `API` (D13, D14), `ANEXOS` (D15, D16), `AGENDA` e `PAINEL` (baixa densidade de decisão; avaliar N03, N05, N06).
