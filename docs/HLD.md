### HLD: Horalis

Versão: 1.0
Data: 2026-12-07
Responsável: Roger Rezende (reconstrução assistida por IA)
Base: código do repositório em main@1f871af

---

### Objetivo técnico
O Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, ele resolve três problemas sobre uma única base de dados compartilhada entre clínicas:

1. Operação da agenda pela equipe da clínica (recepção, administração e profissionais) num painel web: agenda do dia, agendamentos, pacientes, profissionais, anexos e lista de espera.
2. Autoatendimento do paciente por um app móvel, via API REST versionada: consulta de horários livres, marcação, reagendamento e cancelamento.
3. Envio automático de lembretes de consulta, em segundo plano, por WhatsApp com fallback para SMS.

Cada clínica é um tenant isolado logicamente por `tenant_id`. Em 2025-02 eram 900 clínicas ativas (Slack #geral, 2025-02-03).

Dependências com outros sistemas
- WhatsApp Cloud API da Meta (`graph.facebook.com`), envio de lembrete por template aprovado (`app/Lembretes/Canais/WhatsAppCloud.php`).
- Twilio, envio de lembrete por SMS (`app/Lembretes/Canais/SmsTwilio.php`).
- Object storage S3, bucket `horalis-anexos` para anexos dos agendamentos (`config/filesystems.php`, `app/Anexos/ArmazenamentoAnexos.php`). Em desenvolvimento é emulado pelo contêiner `adobe/s3mock`.
- Sentry, captura de exceções (`app/Exceptions/Handler.php`, `config/sentry.php`).
- App do paciente: cliente externo da API `/api/v1`, mantido fora deste repositório.

---

### Arquitetura geral
Monólito Laravel 10 sobre PHP 8.2, com telas Blade renderizadas no servidor e sem frontend separado ([ADR-003](adrs/ADR-003-monolito-laravel-blade-sem-frontend-separado.md)). A mesma imagem (`docker/Dockerfile`) é executada em três papéis: `app` (php-fpm, atende HTTP), `worker` (`php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) e `scheduler` (`php artisan schedule:work`). Um nginx na frente serve `public/` e encaminha PHP por FastCGI para `app:9000`.

Persistência em PostgreSQL ([ADR-004](adrs/ADR-004-postgresql-como-banco-relacional.md)), num schema único em que toda tabela da clínica tem `tenant_id` e um escopo global do Eloquent filtra as consultas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md), que substituiu o schema por clínica da [ADR-005](adrs/ADR-005-schema-postgres-por-clinica-com-search-path.md)). Redis serve fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)), sessão e cache ([ADR-012](adrs/ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md)). Anexos ficam no S3 e são entregues por URL pré-assinada ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).

Ambiente de implantação
- Cloud (AWS), conforme [ADR-010](adrs/ADR-010-migracao-da-vps-para-aws.md), que substituiu a VPS única com deploy por script da [ADR-001](adrs/ADR-001-hospedagem-em-vps-unica-com-deploy-sh.md).
- Último retrato documentado da produção (postmortem de 2022-04-12, `docs/postmortems/2022-04-12-deploy-travado.md`): duas instâncias da aplicação atrás de um balanceador de carga, um PostgreSQL gerenciado (RDS) de instância única, Redis gerenciado (ElastiCache, Slack 2021-06-07) e deploy feito por uma pipeline que atualiza as instâncias e reinicia o worker.
- Não definido: o tipo de computação atual (contêineres gerenciados, VMs ou outro), o número atual de instâncias, se a produção usa esta mesma imagem e o mesmo `docker/entrypoint.sh` e como a pipeline de deploy é feita. O repositório não contém IaC nem configuração de CI.
- Desenvolvimento: `docker-compose.yml` com sete serviços (`nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis`, `s3`). O entrypoint do `app` espera o banco, roda `migrate --force` e `db:seed --force` (o seed é ignorado se já houver clínicas) e só então marca o contêiner como saudável.

Tecnologias principais
- PHP 8.2 (php-fpm) e Laravel 10, com Blade no painel.
- Laravel Sanctum 3 para tokens da API ([ADR-008](adrs/ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md)).
- PostgreSQL 16.
- Redis 7.2 (cliente `predis`).
- S3 via `league/flysystem-aws-s3-v3`.
- nginx 1.27.
- Guzzle (cliente HTTP do Laravel) para WhatsApp Cloud API e Twilio.
- Sentry (`sentry/sentry-laravel` 4).

Padrões adotados
- MVC do Laravel, com regras de domínio em classes de serviço por módulo (`app/Agenda`, `app/Anexos`, `app/Lembretes`, `app/Tenancy`, `app/Criptografia`).
- Multi-tenancy por coluna discriminadora: middleware identifica o tenant, `TenantContext` guarda o tenant da requisição, `TenantScope` filtra e o trait `BelongsToTenant` preenche `tenant_id` na criação ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- Processamento assíncrono por fila e worker dedicado, alimentado por comando agendado ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), que substituiu o lembrete síncrono por cron da [ADR-002](adrs/ADR-002-lembrete-sincrono-por-comando-no-cron.md)).
- Canais de lembrete atrás da interface `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-canal-lembrete-e-sms-twilio.md)), compostos em cadeia de fallback WhatsApp para SMS ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)), com decorador `LogCanal` quando o driver é `log`.
- API REST versionada na URL (`/api/v1`) dentro do monólito ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)).
- Evento de domínio síncrono `AgendamentoStatusAlterado` com listeners registrados explicitamente.
- Criptografia de campo para dados sensíveis e hash com chave para busca exata ([ADR-013](adrs/ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md)).

Nota sobre documentação antiga: `docs/ARQUITETURA.md` descreve o desenho de 2019 (VPS única, e-mail como canal de lembrete, mailhog, schema por clínica). Nada disso é o estado atual; as substituições estão nas ADRs citadas acima. A busca de pacientes com Scout e Meilisearch foi testada e revertida ([ADR-015](adrs/ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md), Rejected); a busca atual é `ilike` por nome e hash exato por CPF.

---

### Componentes e responsabilidades
| Componente | Responsabilidades | Dependências |
| ----------- | ----------------- | ------------ |
| nginx | Ponto de entrada HTTP; serve estáticos de `public/`; gzip; limita corpo a 20 MB; encaminha PHP por FastCGI | app |
| app (php-fpm) | Painel web com sessão; API `/api/v1` com token; validação; regras de agenda; upload de anexos e geração de URL temporária; evento de mudança de status | PostgreSQL, Redis, S3 |
| worker | Consome as filas `notificacoes` e `default`; executa `EnviarLembreteAgendamento` (3 tentativas, timeout de 30 s, backoff de 30, 120 e 300 s) | Redis, PostgreSQL, WhatsApp Cloud API, Twilio |
| scheduler | Executa `lembretes:enfileirar` a cada 10 minutos, sem sobreposição; percorre os tenants e enfileira lembretes das próximas 24 h no fuso de cada clínica | Redis (cache e lock), PostgreSQL |
| Tenancy (`app/Tenancy`, `IdentificarTenant`) | Resolver o tenant do usuário ou paciente autenticado; filtrar consultas; carimbar `tenant_id` em registros novos | PostgreSQL |
| Agenda (`app/Agenda/Disponibilidade.php`) | Calcular horários livres por faixa de disponibilidade e duração do serviço; detectar conflito; aplicar bloqueios e feriados (`config/feriados.php`) | PostgreSQL |
| Lembretes (`app/Lembretes`, `app/Jobs`) | Montar a mensagem; escolher canais por configuração (`config/lembretes.php`); tentar WhatsApp e cair para SMS; marcar `lembrete_enviado_em` | WhatsApp Cloud API, Twilio |
| Anexos (`app/Anexos`) | Gravar arquivo em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}`; registrar metadados; gerar URL pré-assinada de 10 minutos com endpoint público | S3 |
| Criptografia (`app/Criptografia`, casts) | Criptografar CPF e notas clínicas; gerar HMAC-SHA256 do CPF para busca e unicidade | `APP_KEY`, `CPF_HASH_KEY` |
| Comandos operacionais | `pacientes:criptografar` (criptografa dados gravados antes da criptografia por campo); `relatorios:faltas` (taxa de faltas por profissional no mês) | PostgreSQL |
| PostgreSQL | Fonte de verdade de todos os dados de negócio, tokens e jobs falhos | n/a |
| Redis | Fila de jobs, sessões, cache, lock do agendador e deduplicação de lembretes | n/a |
| S3 | Binários dos anexos, privados | n/a |

---

### Fluxo de requisições e de dados
**Fluxo de requisição**
- Painel web (exemplo: criar agendamento, `POST /agendamentos`):
  - nginx recebe e encaminha para o php-fpm do `app`.
  - Middlewares globais (`TrustProxies`, CORS, modo manutenção, tamanho do corpo, normalização de strings) e grupo `web` (cookies criptografados, sessão no Redis, CSRF, bindings).
  - `auth` exige sessão válida; `tenant` (`IdentificarTenant`) carrega o tenant do usuário e o registra no `TenantContext`; a partir daqui todo model com `BelongsToTenant` é filtrado pelo tenant.
  - O controller valida os IDs com `exists` restrito ao `tenant_id`, consulta `Disponibilidade` (dia bloqueado ou feriado, depois conflito de horário) e cria o agendamento; `tenant_id` é preenchido pelo trait.
  - Resposta em redirect com mensagem e tela Blade.
- Mudança de status (painel ou API): `Agendamento::alterarStatus` grava e dispara `AgendamentoStatusAlterado`. Na mesma requisição, `RegistrarMudancaDeStatus` grava log com tenant, de, para e usuário; `AvisarListaEspera`, em cancelamento, marca `avisado_em` nas entradas da lista de espera daquele dia e profissional e grava log.
- API do app do paciente:
  - `POST /api/v1/auth/token` recebe e-mail, senha, slug da clínica e nome do dispositivo; resolve o tenant pelo slug, valida a senha do paciente e devolve token Bearer do Sanctum.
  - Demais rotas passam por `throttle:api` (60 por minuto por usuário ou IP), `auth:sanctum` e `tenant`.
  - `GET /api/v1/horarios` calcula horários livres no fuso da clínica.
  - `POST /api/v1/agendamentos` abre transação, trava o profissional com `lockForUpdate`, responde 409 se o horário acabou de ser ocupado ou 422 se está fora da agenda, cria o agendamento e, com `reagendar_de`, cancela o anterior.
  - `DELETE /api/v1/agendamentos/{id}` cancela um agendamento do próprio paciente.
- Anexos: upload (até 10 MB; pdf, jpg, png, txt) vai para o S3 e gera linha em `anexos`; o download responde redirect para URL pré-assinada válida por 10 minutos.

**Fluxo de dados**
- Agendamento: formulário do painel ou JSON do app → validação e regras de agenda → tabela `agendamentos` (PostgreSQL), com `notas_clinicas` criptografadas.
- Lembrete: `scheduler` (a cada 10 min) → seleção por tenant de agendamentos `agendado` ou `confirmado`, sem `lembrete_enviado_em`, nas próximas 24 h → deduplicação com `Cache::add("lembretes:enfileirado:{id}")` por 1 h no Redis → job na fila `notificacoes` (Redis) → `worker` carrega agendamento, paciente, profissional, serviço e tenant → `CanalComFallback` (WhatsApp se o paciente aceita e tem telefone; senão ou em falha, SMS) → API externa → `lembrete_enviado_em` gravado. Se todos os canais falham, o job é retentado e, esgotadas as tentativas, vai para `failed_jobs`.
- Paciente: cadastro no painel → CPF validado → `cpf` criptografado e `cpf_hash` (HMAC) calculado ao salvar → tabela `pacientes`. Busca por CPF compara o hash.
- Anexo: arquivo enviado → S3 (caminho com tenant e agendamento) → metadados em `anexos` → leitura via URL pré-assinada.

---

### Modelo de dados (alto nível)
Entidades principais
- `tenants`: clínica (nome, slug único, timezone).
- `users`: equipe da clínica (papel `admin`, `recepcao` ou `profissional`; e-mail único global).
- `profissionais`: profissionais de saúde (especialidade, registro, ativo).
- `servicos`: tipos de atendimento com duração em minutos.
- `disponibilidades`: faixas de horário por dia da semana de cada profissional.
- `bloqueios`: períodos sem atendimento, por profissional ou da clínica inteira (`profissional_id` nulo).
- `pacientes`: dados do paciente (CPF criptografado, `cpf_hash`, telefone, e-mail único por clínica, senha do app, opt-in de WhatsApp); autenticável pela API.
- `agendamentos`: consulta (início, fim, status `agendado`, `confirmado`, `cancelado`, `faltou` ou `realizado`, `lembrete_enviado_em`, link de teleconsulta, convênio, notas clínicas criptografadas).
- `anexos`: metadados de arquivos de um agendamento (caminho no S3, nome original, tipo, tamanho).
- `lista_espera`: pedido de encaixe por data, com profissional e serviço opcionais e `avisado_em`.
- `personal_access_tokens`: tokens do Sanctum, polimórficos (hoje usados por `pacientes`).
- `failed_jobs`: jobs que esgotaram as tentativas.

Relações
- Tenant 1:N com todas as entidades da clínica, por `tenant_id`, com chave estrangeira e índice. Em `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos` e `anexos` a coluna é anulável; em `lista_espera` é obrigatória; em `users` é obrigatória e indexada, sem chave estrangeira.
- Profissional 1:N disponibilidades, bloqueios e agendamentos.
- Paciente 1:N agendamentos; 1:N tokens de acesso.
- Agendamento N:1 paciente, profissional e serviço; 1:N anexos (remoção em cascata).
- Lista de espera N:1 paciente; N:1 profissional e serviço, ambos opcionais.

Fonte de verdade
- PostgreSQL para todos os dados de negócio.
- S3 para o conteúdo dos anexos.
- Redis guarda apenas estado volátil (fila, sessão, cache, locks); não é fonte de verdade.

---

### Interfaces públicas
| Nome | Tipo | Protocolo | Exposição | SLAs/Limites |
| ---- | ---- | ---------- | --------- | ------------- |
| Painel web (`/login`, `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/lista-espera`, `/anexos`) | UI | HTTP, HTML (Blade), sessão por cookie | Externa (equipe da clínica) | Upload até 10 MB na aplicação e 20 MB no nginx; listagem de pacientes paginada em 20; SLA não definido |
| API do paciente `/api/v1` (`auth/token`, `horarios`, `agendamentos`) | API | REST, JSON, token Bearer | Externa (app do paciente) | 60 requisições por minuto por usuário ou IP; paginação de 20; SLA não definido |
| `/health` | API | HTTP, JSON | Externa | Resposta fixa `ok`; sem SLA |
| Fila `notificacoes` (e `default`) | Queue | Redis (fila do Laravel) | Interna | 3 tentativas; `retry_after` de 90 s; timeout do job 30 s e do worker 60 s |
| Saída para WhatsApp Cloud API, Twilio e S3 | API (cliente) | HTTPS | Externa (de saída) | Timeout de 10 s por chamada de lembrete |

---

### Considerações de escalabilidade e disponibilidade
Abordagem geral
- O `app` não guarda estado local: sessão e cache estão no Redis ([ADR-012](adrs/ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md)) e arquivos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Isso permite várias instâncias atrás do balanceador.
- O envio de lembretes é desacoplado da requisição e do agendador pela fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)); o `worker` escala aumentando processos.
- O `scheduler` deve rodar em uma única instância: o comando usa `withoutOverlapping`, mas não `onOneServer`. A deduplicação por agendamento no Redis evita enfileirar o mesmo lembrete duas vezes dentro de 1 h.

Técnicas aplicadas
- Balanceamento de carga entre instâncias do `app` (produção, conforme postmortem de 2022).
- Fila com retentativas e backoff (30, 120, 300 s); timeouts encadeados job 30 s < worker 60 s < `retry_after` 90 s, ajustados depois de jobs duplicados com instabilidade do Twilio (Slack #arquitetura, 2024-03-12).
- Fallback de canal: WhatsApp e, em falha ou sem opt-in, SMS ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- Controle de concorrência na marcação pela API: transação com `lockForUpdate` no profissional.
- Rate limiting na API (60 por minuto).
- Índices em `tenant_id`, `(profissional_id, inicio)` de agendamentos, `cpf_hash`, `convenio` e `(tenant_id, data_desejada)` da lista de espera.
- Sem particionamento ou sharding: todas as clínicas compartilham um banco e um schema ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

Meta de disponibilidade
- Não definido. Não há meta nem medição registrada; manutenções do RDS são anunciadas com indisponibilidade de cerca de 10 minutos (Slack #arquitetura, 2024-02-07).

---

### Segurança
Autenticação
- Painel: sessão (guard `web`, provider `users`), cookie `http_only` e `same_site=lax`; a flag `secure` depende de `SESSION_SECURE_COOKIE`.
- App do paciente: token opaco do Sanctum, um por dispositivo, emitido para `pacientes` com e-mail, senha e slug da clínica ([ADR-008](adrs/ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md)). `sanctum.expiration` é `null` e os tokens são criados sem validade.
- Senhas de usuários e pacientes com hash (cast `hashed`).

Autorização
- Isolamento entre clínicas: o middleware `tenant` define o tenant pela identidade autenticada e o `TenantScope` filtra toda consulta de model da clínica; validações `exists` e `unique` também filtram por `tenant_id`.
- Na API, o paciente só lista, cria e cancela os próprios agendamentos (consultas a partir de `$request->user()->agendamentos()`).
- Não há autorização por papel no painel: o campo `papel` existe, mas não há policies nem gates (`AuthServiceProvider` vazio).

Proteção de dados
- CPF e notas clínicas criptografados no banco com o cast `encrypted` (AES-256-CBC com `APP_KEY`); CPF buscável por HMAC-SHA256 com `CPF_HASH_KEY` ([ADR-013](adrs/ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md)).
- `cpf`, `cpf_hash` e `senha` ocultos na serialização do paciente; a API devolve só campos do recurso `AgendamentoResource`.
- Anexos privados no S3, acessíveis só por URL pré-assinada de 10 minutos, gerada depois de passar pelo filtro de tenant ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
- Sentry sem PII padrão e sem bindings de SQL (`send_default_pii=false`, `sql_bindings=false`).
- Em trânsito: conexão com o PostgreSQL em `sslmode=prefer`; chamadas externas em HTTPS. A terminação TLS na borda não está no repositório (não definido).
- Retenção de dados: não definido.

Gestão de segredos
- Por variáveis de ambiente (`.env`): `APP_KEY`, `CPF_HASH_KEY`, credenciais do banco, AWS, WhatsApp, Twilio e Sentry. O cofre usado em produção não está definido no repositório.

---

### Observabilidade
Logs
- `Log::info` e `Log::warning` com contexto estruturado em array: mudança de status (agendamento, tenant, de, para, usuário), aviso da lista de espera, falha de canal de lembrete e envio pelo driver `log`.
- Canal padrão `stack` → `single` (arquivo); o `.env.example` usa `stderr`. O canal de produção não está definido no repositório.

Métricas
- Não há métricas próprias da aplicação. Métricas a definir estão em Decisões pendentes.

Tracing
- Sentry configurado para tracing de jobs de fila e SQL, mas com `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`. A amostragem em produção não está definida.

Dashboards e alertas
- Sentry recebe as exceções não tratadas (`Integration::captureUnhandledException`).
- `/health` responde `ok` fixo, sem verificar banco, Redis ou S3; o healthcheck do compose só verifica o arquivo `/tmp/horalis-pronto`.
- Dashboards e alertas: não definido.

---

### Riscos arquiteturais e mitigação
As probabilidades abaixo são avaliação desta reconstrução, feita a partir do código; não há medição.

#### R1. Vazamento entre clínicas em código sem contexto de tenant
- **Probabilidade:** média
- **Impacto:** alto. `tenant_id` é anulável em 7 tabelas e o `TenantScope` não filtra quando não há tenant no contexto (jobs, comandos, seeders). Código em segundo plano que esquecer o filtro manual lê ou altera dados de todas as clínicas; `EnfileirarLembretes` e `RelatorioFaltas` filtram à mão.
- **Mitigação:**
  - Tornar `tenant_id` obrigatório depois de conferir que não há linhas nulas.
  - Fazer o escopo falhar, em vez de não filtrar, quando não houver contexto, com desativação explícita onde o acesso global for intencional.
  - Testes de isolamento cobrindo jobs e comandos.
- **Plano de contingência:** auditoria por consulta das linhas com `tenant_id` nulo e dos logs de mudança de status por tenant.

#### R2. Job de lembrete sem `tenant_id` no payload
- **Probabilidade:** média
- **Impacto:** médio. A ata de 2022-05-20 combinou que os jobs carregariam o `tenant_id`; `EnviarLembreteAgendamento` recebe só o ID do agendamento e roda sem contexto de tenant, o que mantém o job dependente do R1.
- **Mitigação:**
  - Incluir `tenant_id` no payload e definir o `TenantContext` no início do job.
- **Plano de contingência:** conferir pelos logs e por `failed_jobs` lembretes com dados de clínica trocados.

#### R3. Ausência de autorização por papel no painel
- **Probabilidade:** alta
- **Impacto:** alto. Recepção e profissional fazem tudo que o admin faz, inclusive ler notas clínicas criptografadas (que são decifradas na leitura).
- **Mitigação:**
  - Policies por papel para notas clínicas, anexos e alteração de status.
- **Plano de contingência:** restringir telas sensíveis por middleware enquanto as policies não existem.

#### R4. Tokens da API sem expiração
- **Probabilidade:** média
- **Impacto:** médio. Token de dispositivo perdido continua válido indefinidamente; a coluna `expires_at` existe desde 2023 e não é usada.
- **Mitigação:**
  - Definir `sanctum.expiration` ou passar validade em `createToken`, com renovação no app.
- **Plano de contingência:** revogação manual dos tokens do paciente em `personal_access_tokens`.

#### R5. Proxies não confiáveis atrás do balanceador
- **Probabilidade:** alta
- **Impacto:** médio. `TrustProxies::$proxies` voltou a `null` em `40d1dc9` (2023-07-11). Atrás do balanceador, o IP do cliente vira o do balanceador: o rate limit por IP da API (inclusive em `auth/token`) passa a ser um balde único para todos, e o esquema HTTPS não é detectado em URLs geradas.
- **Mitigação:**
  - Configurar os IPs ou a faixa do balanceador como proxies confiáveis.
- **Plano de contingência:** aumentar o limite temporariamente se o app começar a receber 429 em massa.

#### R6. Paciente sem telefone fica sem lembrete, sem registro
- **Probabilidade:** média
- **Impacto:** médio. `telefone` é anulável na tabela; sem telefone nenhum canal aceita o paciente e o job termina com falha, sem distinção entre "sem contato" e "falha do provedor". Sem opt-in de WhatsApp o lembrete vai direto por SMS.
- **Mitigação:**
  - Tratar "sem canal aplicável" como resultado registrado, e não como falha retentada.
  - Relatório de pacientes sem telefone por clínica.
- **Plano de contingência:** reenvio manual pela recepção.

#### R7. Chave de deduplicação de lembrete sem tenant
- **Probabilidade:** baixa
- **Impacto:** baixo. A chave perdeu o `tenant_id` em `827b1b7`. Com tabela única os IDs são globais, então hoje não há colisão; o risco só volta se os dados forem particionados de novo com IDs por partição.
- **Mitigação:**
  - Incluir o `tenant_id` na chave por robustez.
- **Plano de contingência:** limpar as chaves `lembretes:enfileirado:*` do Redis.

#### R8. Lista de espera "avisada" sem mensagem
- **Probabilidade:** alta
- **Impacto:** médio. `AvisarListaEspera` marca `avisado_em` e grava log, mas não envia nada ao paciente; a tela pode indicar um aviso que não aconteceu.
- **Mitigação:**
  - Enviar o aviso pelo mesmo `CanalLembrete`, via fila, e só então marcar `avisado_em`.
- **Plano de contingência:** recepção contata manualmente as entradas marcadas.

#### R9. Calendário de feriados desatualizado
- **Probabilidade:** alta
- **Impacto:** médio. `config/feriados.php` tem feriados móveis só até 2020 e feriados fixos nacionais iguais para todas as clínicas; a agenda oferece horários em feriados móveis atuais e em feriados locais.
- **Mitigação:**
  - Manter o calendário fora do código (tabela por clínica ou por cidade) ou calcular os feriados móveis.
- **Plano de contingência:** criar `bloqueios` da clínica inteira para as datas.

#### R10. Pontos únicos de falha em Redis e PostgreSQL
- **Probabilidade:** média
- **Impacto:** alto. Um Redis concentra fila, sessão, cache e locks: se cair, ninguém fica logado e os lembretes param. Um PostgreSQL atende todas as clínicas.
- **Mitigação:**
  - Réplica ou failover gerenciado para Redis e PostgreSQL.
  - Separar a conexão de fila da de sessão e cache.
- **Plano de contingência:** janela de indisponibilidade comunicada e reenfileiramento dos lembretes pelo próximo ciclo do agendador (o comando reprocessa tudo que ainda não tem `lembrete_enviado_em`).

#### R11. Observabilidade insuficiente
- **Probabilidade:** alta
- **Impacto:** médio. `/health` não verifica dependências, não há métricas de fila nem de taxa de entrega de lembretes, e o tracing está desligado; falhas silenciosas (R6, R8) só aparecem por reclamação.
- **Mitigação:**
  - Health check com banco, Redis e S3.
  - Métricas de tamanho de fila, jobs falhos e entregas por canal.
  - Alertas no Sentry.
- **Plano de contingência:** consulta periódica a `failed_jobs` e aos logs de falha de canal.

#### R12. PII em log pelo driver `log` dos canais
- **Probabilidade:** baixa
- **Impacto:** alto. `LogCanal` grava telefone e o texto do lembrete (nome do paciente, clínica, profissional). Se o driver `log` ficar ativo fora de desenvolvimento, dados pessoais vão para o log.
- **Mitigação:**
  - Mascarar telefone e mensagem no `LogCanal` e impedir o driver `log` em produção.
- **Plano de contingência:** expurgo dos logs afetados.

#### R13. Migrations na subida do contêiner
- **Probabilidade:** baixa (depende de como a produção roda, não definido)
- **Impacto:** alto. `docker/entrypoint.sh` executa `migrate --force` a cada início do `app`. Se a produção usar esta imagem com várias instâncias, migrations rodam em paralelo e junto com o código novo, o cenário do postmortem de 2022-04-12.
- **Mitigação:**
  - Executar migrations em um passo único da pipeline, antes de trocar as instâncias, e deixar o entrypoint migrar só em desenvolvimento.
- **Plano de contingência:** pausar o worker e seguir o procedimento do postmortem (janela fora do horário comercial).

#### R14. Perda das chaves de criptografia
- **Probabilidade:** baixa
- **Impacto:** alto. Trocar ou perder `APP_KEY` torna CPF e notas clínicas ilegíveis; trocar `CPF_HASH_KEY` quebra a busca e a unicidade por CPF. Não há rotação prevista.
- **Mitigação:**
  - Guardar as chaves em cofre com backup e definir procedimento de rotação (recriptografia e recálculo de `cpf_hash`, aproveitando o padrão do comando `pacientes:criptografar`).
- **Plano de contingência:** restaurar a chave anterior a partir do cofre.

---

### ADRs e próximos passos
ADRs associados
- [ADR-003: Monólito Laravel com telas renderizadas em Blade, sem front-end separado](adrs/ADR-003-monolito-laravel-blade-sem-frontend-separado.md)
- [ADR-004: PostgreSQL como banco relacional](adrs/ADR-004-postgresql-como-banco-relacional.md)
- [ADR-006: Fila Redis com worker dedicado e um job por lembrete](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
- [ADR-007: Interface de canal plugável para lembretes e SMS via Twilio no lugar do e-mail](adrs/ADR-007-interface-canal-lembrete-e-sms-twilio.md)
- [ADR-008: Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT](adrs/ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md)
- [ADR-009: API REST versionada na URL dentro do monólito, para o app do paciente](adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)
- [ADR-010: Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner)](adrs/ADR-010-migracao-da-vps-para-aws.md)
- [ADR-011: Anexos no S3 com URL pré-assinada de curta duração](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)
- [ADR-012: Sessão e cache no Redis para a aplicação rodar em mais de uma instância](adrs/ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md)
- [ADR-013: Criptografia de campo para CPF e notas clínicas, com hash para busca por CPF](adrs/ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md)
- [ADR-014: Schema único com coluna de tenant e escopo global na aplicação](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
- [ADR-016: WhatsApp (Cloud API da Meta, direto) como canal principal de lembrete, com fallback para SMS e opt-in](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)
- Histórico, não vigente: [ADR-001](adrs/ADR-001-hospedagem-em-vps-unica-com-deploy-sh.md), [ADR-002](adrs/ADR-002-lembrete-sincrono-por-comando-no-cron.md) e [ADR-005](adrs/ADR-005-schema-postgres-por-clinica-com-search-path.md) (Superseded); [ADR-015](adrs/ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md) (Rejected). Índice completo em [adrs/README.md](adrs/README.md).

Decisões pendentes
- Topologia de produção atual: tipo de computação, número de instâncias, uso desta imagem e do entrypoint, pipeline de deploy, terminação TLS e cofre de segredos (não definido no repositório).
- Metas de disponibilidade e latência do painel e da API, e como medi-las.
- Métricas e alertas mínimos (fila, jobs falhos, entrega por canal, erros por rota) e amostragem de tracing.
- Modelo de autorização por papel no painel.
- Política de expiração de tokens do app.
- Política de retenção de dados de pacientes e anexos.
- Fonte do calendário de feriados (nacional, estadual, municipal, por clínica).

Próximos passos
- Endereçar os riscos de isolamento (R1, R2) e de autorização (R3) antes de novas features sobre dados clínicos.
- Corrigir `TrustProxies` (R5) e definir expiração de tokens (R4).
- Melhorar health check, métricas e alertas (R11).
- Registrar em ADR as decisões pendentes acima à medida que forem tomadas.
