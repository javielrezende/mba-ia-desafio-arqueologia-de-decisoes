# Diagramas C4 - Horalis

Base: docs/hld-c4@1f871af
Fontes usadas: código (docker-compose.yml, docker/nginx/default.conf, routes/, app/, config/, .env.example, composer.json), docs/HLD.md, docs/adrs/mapping.md, docs/adrs/ (ADRs), docs/postmortems/2022-04-12-deploy-travado.md (contexto).

## Arquivos de Diagram Gerados

**Criados**:
- `horalis-c1.puml` - C1 System Context do sistema
- `horalis-c2.puml` - C2 Container do sistema
- `horalis-c3.puml` - C3 Component do container `app`

**Pulados**:
- C4 (código): fora de escopo no enunciado do desafio.
- C3 dos containers `worker`, `scheduler` e `nginx`: regra do desafio (um único C3, do `app`). Worker e scheduler executam o mesmo código do `app` e aparecem como componentes "Lembretes" e "Canais de lembrete" no C3.

**Disponíveis sob pedido**: nenhum (regra do desafio limita o C3 ao `app`).

## Containers
| id | Container | Tecnologia | Responsabilidade |
|---|---|---|---|
| nginx | nginx | nginx 1.27.5-alpine | Entrada HTTP, estáticos, FastCGI para o app |
| app | app | PHP 8.2, Laravel 10, php-fpm | Painel, API, regras de agenda |
| worker | worker | PHP 8.2, `queue:work redis` | Envio de lembretes |
| scheduler | scheduler | PHP 8.2, `schedule:work` | Enfileira lembretes a cada 10 min |
| postgres | postgres | PostgreSQL 16.15 | Dados de negócio |
| redis | redis | Redis 7.2.16 | Fila, sessão, cache, locks |
| s3 | S3 (s3mock em dev) | S3 / `adobe/s3mock` 4.7.0 | Anexos, bucket `horalis-anexos` |
| app-mobile | App do paciente | App móvel (externo) | Cliente da API `/api/v1` |

O serviço `s3` do compose é o `adobe/s3mock`, substituto local do S3. No diagrama aparece como S3 externo com nota "Em dev: s3mock".

## Rastreabilidade
| Elemento | Nível | Origem | Evidência |
|---|---|---|---|
| Equipe da clínica | C1, C2 | doc | docs/HLD.md (Objetivo técnico); rotas web em routes/web.php |
| Paciente | C1 | doc | docs/HLD.md (autoatendimento pelo app) |
| App do paciente | C1, C2 | doc | docs/HLD.md; routes/api.php (`/api/v1`) |
| Horalis | C1 | doc | docs/HLD.md |
| WhatsApp Cloud API | C1-C3 | código | app/Lembretes/Canais/WhatsAppCloud.php:32 |
| Twilio | C1-C3 | código | app/Lembretes/Canais/SmsTwilio.php:28 |
| S3 | C1-C3 | código | app/Anexos/ArmazenamentoAnexos.php; docker-compose.yml (serviço s3); .env.example `AWS_ENDPOINT` |
| Sentry | C1-C3 | código | app/Exceptions/Handler.php:6; composer.json |
| nginx | C2 | código | docker-compose.yml (nginx); docker/nginx/default.conf:21 (`fastcgi_pass app:9000`) |
| app | C2 | código | docker-compose.yml (app); docker/Dockerfile |
| worker | C2 | código | docker-compose.yml (`queue:work redis --queue=notificacoes,default`) |
| scheduler | C2 | código | docker-compose.yml (`schedule:work`); app/Console/Kernel.php:15 |
| postgres | C2 | código | docker-compose.yml; .env.example `DB_*` |
| redis | C2 | código | docker-compose.yml; .env.example `REDIS_*` |
| Rel nginx -> app (FastCGI) | C2 | código | docker/nginx/default.conf:21 |
| Rel app/worker/scheduler -> postgres (SQL/TCP 5432) | C2 | código | .env.example `DB_HOST`, `DB_PORT` |
| Rel -> redis (Redis protocol) | C2 | código | .env.example `REDIS_*`; docker-compose.yml |
| Rel app -> S3 (S3 API/HTTPS) | C2 | código | app/Anexos/ArmazenamentoAnexos.php |
| Rel worker -> WhatsApp/Twilio (HTTPS) | C2 | código | app/Lembretes/Canais/*.php |
| Rel app/worker -> Sentry | C2 | inferido | Handler integra o Sentry em toda exceção; o worker usa o mesmo Handler e código (mesma imagem) |
| Rel equipe/app-mobile -> nginx (HTTP/HTTPS) | C2 | inferido | nginx é a única porta publicada do compose; HTTPS na borda "não definido" no HLD |
| Painel Web | C3 | código | routes/web.php; app/Http/Controllers/*; resources/views |
| API do Paciente | C3 | código | routes/api.php; app/Http/Controllers/Api/V1/* |
| Tenancy | C3 | código | app/Tenancy/*; app/Http/Middleware/IdentificarTenant.php:11 |
| Agenda | C3 | código | app/Agenda/Disponibilidade.php:12; app/Models/* |
| Eventos de status | C3 | código | app/Events/AgendamentoStatusAlterado.php; app/Listeners/* |
| Anexos | C3 | código | app/Anexos/ArmazenamentoAnexos.php:12 |
| Criptografia | C3 | código | app/Criptografia/HashCpf.php; casts em app/Models/Paciente.php |
| Lembretes | C3 | código | app/Console/Commands/EnfileirarLembretes.php:33-34; app/Jobs/EnviarLembreteAgendamento.php:13 |
| Canais de lembrete | C3 | código | app/Lembretes/CanalLembrete.php:7; CanalComFallback.php:9; FabricaDeCanais.php:24 |
| Rel Painel/API -> Tenancy | C3 | código | routes/web.php e routes/api.php (middleware `tenant`) |
| Rel Painel -> Anexos | C3 | código | routes/web.php (`AnexoController`) |
| Rel Agenda -> Eventos | C3 | doc | docs/HLD.md (`Agendamento::alterarStatus` dispara o evento) |
| Rel Painel -> Sentry | C3 | inferido | Handler da aplicação reporta exceções de qualquer entrada |
| Rel Painel -> Redis (sessão) | C3 | doc | docs/HLD.md; config/session.php (driver redis) |

Elementos [inferido]: 3 relações (Sentry em app/worker no C2, entrada HTTP via nginx no C2, Sentry no C3). Nos diagramas não há notes "Inferido" pois são relações, não elementos.

## Divergências entre documentação e código
- docs/ARQUITETURA.md (2019) descreve VPS única, e-mail como canal, mailhog e schema por clínica. Nada disso existe no HEAD; os diagramas seguem o código.
- Mapping e HLD citam a produção em AWS (RDS, ElastiCache, balanceador) apenas por rastros; o repositório não tem IaC. Os diagramas não retratam essa topologia.

Total de divergências: 2.

## Descrições dos Diagrams

### C1 - System Context
- **Audience**: Stakeholders, Product Managers
- **Key Elements**: equipe da clínica, paciente e app, WhatsApp, Twilio, S3, Sentry
- **Business Value**: SaaS multi-clínica que organiza agenda e reduz faltas com lembretes automáticos.

### C2 - Container
- **Audience**: Architects, Technical Leads
- **Key Containers**: nginx, app (Laravel 10), worker, scheduler, PostgreSQL 16, Redis 7.2, S3
- **Deployment Context**: sete serviços do compose; topologia de produção não definida no repositório.

### C3 - Component (app)
- **Audience**: Tech Leads, Senior Developers
- **Key Components**: Painel Web, API do Paciente, Tenancy, Agenda, Eventos de status, Anexos, Criptografia, Lembretes, Canais de lembrete
- **Integration Points**: PostgreSQL, Redis, S3, WhatsApp, Twilio, Sentry

## Resultados da Validação

### Checklist
- [x] Elementos rastreados para as fontes ou marcados como inferidos
- [x] Nada que deixou de existir (schema por clínica, e-mail, VPS, Meilisearch, mailhog, minio, X-Clinica)
- [x] Tecnologias correspondem ao código (compose, composer.json)
- [x] Progressão C1, C2, C3
- [x] Includes `<C4/...>` e SHOW_LEGEND() nos três diagramas
- [x] Toda Rel do C2 com tecnologia/protocolo
- [x] Texto em pt-BR, termos técnicos em inglês
- [x] `-checkonly` sem erros

### Verificação de Consistência
- Nomes de containers, atores e sistemas externos seguem docs/HLD.md.
- Nenhum C4 de código gerado, conforme o desafio.
