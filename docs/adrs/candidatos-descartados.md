# Candidatos Descartados

Candidatas avaliadas e descartadas pela regra dos 3 Es (Estrutural, Evidente, Estável), por Red Flags ou por score abaixo de 75. Uma entrada por candidata. Datas e hashes conferidos com `git cat-file -e` e `git log`. O ID (Nxx) é o do `mapping.md`.

## Módulo CROSS

### N07: Upgrades de Laravel e PHP (6, 8, 9, 10)
- **Evidência**: `5f57d55` (2019-12-10, Laravel 6 e PHP 7.4), `2069974` (2021-01-12, Laravel 8 e PHP 8.0), `9cae2ef` (2022-09-13, Laravel 9 e PHP 8.1), `40d1dc9` (2023-07-11, Laravel 10 e PHP 8.2); Slack #arquitetura 2023-07-05 10:00.
- **3 Es que falhou**: Estrutural. São manutenção da decisão do monólito Laravel (Red Flag 5: parte de uma decisão maior); o framework não mudou. Entram como histórico em [ADR-003](ADR-003-monolito-laravel-blade-sem-frontend-separado.md).

### N08: php-cs-fixer trocado por Pint
- **Evidência**: `d747518` (2019-04-25, php-cs-fixer), `d179407` (2023-01-10, troca por Pint), `97ab0bf` (2023-01-10, formatação); Slack #geral 2023-01-10 10:00.
- **3 Es que falhou**: Estrutural. Ferramenta de estilo de código, sem efeito sobre a arquitetura e reversível em dias (Red Flag 4).

### N09: Tags fixas de imagem no compose, banco de testes `horalis_test` e entrypoint que aguarda o Postgres
- **Evidência**: `989d7cc` (2025-11-18), `5bedfc9` (2025-10-14), `eff7ee9` (2025-03-11); Slack #arquitetura 2025-03-11 15:00.
- **3 Es que falhou**: Estrutural. Detalhes do ambiente de desenvolvimento (Red Flag 3), sem impacto sobre produção nem contratos externos.

### N04: Mailhog no compose de desenvolvimento
- **Evidência**: `c5c258b` (2019-04-01, introdução), `9ca4b39` (2024-06-11, "remove mailhog do compose"); `docs/ARQUITETURA.md`, seção Infraestrutura.
- **3 Es que falhou**: Estrutural. Captura de e-mail é ferramenta só de desenvolvimento (Step 0 exclui), não roda em produção.

### N10: Rota de health check, log em stderr e log diário
- **Evidência**: `3f8c39d` (2021-06-22, `/health`), `69b2887` (2021-05-11, `LOG_CHANNEL=stderr`), `abd9fdd` (2019-08-20, log diário).
- **3 Es que falhou**: Estrutural. São consequências da migração para a AWS (Red Flag 5) e ficam em [ADR-010](ADR-010-migracao-da-vps-para-aws.md). Cada item isolado é pequeno (1 a 2 arquivos).

### N11: Fuso horário e idioma padrão (America/Sao_Paulo e pt_BR)
- **Evidência**: `9657955` (2019-04-03, "config pt-br e timezone de sp").
- **3 Es que falhou**: Estrutural. Valores de configuração (Red Flag 3), sem estratégia por trás e sem rastro de discussão.

### N16: `composer.lock` passa a ser versionado
- **Evidência**: `40d1dc9` (2023-07-11, primeiro commit que adiciona `composer.lock`); Slack #arquitetura 2023-07-05 10:05 ("o composer.lock vai passar a ser versionado").
- **3 Es que falhou**: Estrutural. Detalhe de build, reversível em minutos (Red Flag 4), registrado dentro do upgrade para Laravel 10.

### N33: Compressão gzip no nginx
- **Evidência**: `239b90b` (2024-11-12, "chore(infra): gzip no nginx": 3 linhas em `docker/nginx/default.conf` e 1 em `docker-compose.yml`). Nenhum rastro em `contexto/`.
- **3 Es que falhou**: Estrutural. Ajuste de configuração do servidor web (Red Flag 3), em 2 arquivos, reversível em minutos, sem efeito sobre a forma do sistema. Também falha em Evidente: não há motivo nem discussão registrados.

### N34: Versões de PostgreSQL e Redis no compose (Postgres 11 → 13 → 15 → 16; Redis 7)
- **Evidência**: `c5c258b` (2019-04-01, `postgres:11`), `ea99585` (2022-01-18, "postgres 13 no compose"), `3962b4f` (2023-04-11, "redis 7 e postgres 15"), `c83bd4a` (2024-05-14, "postgres 16"). Nenhum rastro em `contexto/` discute versão.
- **3 Es que falhou**: Estrutural. Atualização de versão da mesma tecnologia (Red Flag 5, manutenção): a escolha do banco está na ADR-004 e a do Redis na ADR-006; trocar a versão não muda como o sistema é construído.

### N06: Sentry para monitoramento de erros
- **Evidência**: `2bc64ae` (2019-09-10, "sentry": `sentry-laravel`, `config/sentry.php`, `app/Exceptions/Handler.php`), `4e03756` (2024-09-24, `sentry-laravel` 4). Citado como detector do incidente em `docs/postmortems/2022-04-12-deploy-travado.md` ("O que funcionou") e no Slack #arquitetura 2022-04-12 10:18.
- **3 Es que falhou**: Estrutural, e score abaixo de 75 (dimensões estimadas: escopo 10, custo de mudança 5, conhecimento 5 = 25). É um SDK configurado por uma variável de ambiente (`SENTRY_LARAVEL_DSN`), em 3 arquivos, e pode ser trocado em dias. Não é Step 0 (serviço SaaS externo, não infraestrutura própria). Os rastros mostram o uso, não o porquê da escolha nem alternativas. **Needs Input:** por que o Sentry foi escolhido em 2019 e o que se comparou. Se o time quiser registrá-lo como ADR, esse motivo é o que falta. A ação de alerta do postmortem ("Alerta no Sentry quando um mesmo erro passar de 500 eventos em 5 minutos") é configuração operacional, não decisão.

### N35: Busca de pacientes com Laravel Scout e Meilisearch (teste de duas semanas, revertido; D19 do `mapping.md`)
- **Evidência**: `contexto/slack/geral.md` 2023-05-09 11:00 a 11:12 (reclamação das clínicas grandes sobre nomes com erro ou sem acento; Rafael Lima: "ok, mas é teste. duas semanas e a gente decide"); `a08461f` (2023-05-16, "feat: busca de pacientes com scout (poc)"), `0494bd3` (2023-05-16, "chore: meilisearch no compose"), `8629f57` (2023-05-18, "feat: indexa pacientes no meilisearch"); `contexto/slack/geral.md` 2023-05-24 10:00 e 10:05 (índice desatualizado depois de um reinício do Meilisearch); 2023-06-06 10:30 a 10:35 ("não compensou": "mais um serviço pra manter (índice, reindexação quando falha, backup, alerta), e pro volume atual a diferença foi pequena"; "a busca de hoje no banco dá conta"); reverts `a9de541`, `307e564` e `c99efbb` (2023-06-06); container desligado em 2023-06-07 14:10.
- **3 Es que falhou**: Estável. Foi aprovado explicitamente como experimento de duas semanas e revertido 21 dias depois do primeiro commit, sem chegar ao estado atual do sistema. Também falha em Estrutural olhando o HEAD: nada de Scout, `config/scout.php` ou serviço `meilisearch` restou no código nem no compose, e a busca de pacientes continua no PostgreSQL ([ADR-004](ADR-004-postgresql-como-banco-relacional.md)), com `ilike` por nome e `cpf_hash` por CPF ([ADR-013](ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md)). Um experimento descartado não é matéria de ADR. Na primeira entrega ele foi registrado como ADR-015 (Rejected); saiu na revisão de 2026-12-24 e a ADR seguinte (WhatsApp) passou a ser a ADR-015.

## Módulo TENANT

### N13: Alternativas rejeitadas do modelo de multi-tenancy (migração paralela por schema, banco por clínica, Row Level Security)
- **Evidência**: `contexto/atas/2022-05-20-reuniao-tenancy.md`, opções (a), (b) e (c); nenhum commit as implementa.
- **3 Es que falhou**: Estrutural. Nunca foram implementadas, então não há estrutura no sistema; são alternativas consideradas e entram em "Alternativas" e em "Divergências" de [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md). A ata diz que RLS pode ser revisitada; se for, vira outra decisão.

### N17: Identificação do tenant na API pelo cabeçalho `X-Clinica`
- **Evidência**: `contexto/slack/arquitetura.md` 2021-02-18 15:20; `827b1b7` (2022-06-28, cria `IdentificarTenantPorCabecalho`); `9356b12` (2022-07-12, "tenant identificado pelo dono do token", remove o middleware).
- **3 Es que falhou**: Estável. Na forma pós-unificação durou 14 dias (2022-06-28 a 2022-07-12), e antes disso era só o meio de ajustar o `search_path` do schema por clínica. A correção para o dono do token é detalhe de um endpoint (Red Flag 5) e entra nos ADRs de schema único (divergência ata × código) e, no módulo API, na decisão do Sanctum.

### N18: Comandos temporários de migração entre modelos (`tenancy:unificar-schemas` e a conversão em `pacientes:criptografar`)
- **Evidência**: `f60eb60` (2022-06-14, cria `UnificarSchemas`), `d7a7363` (2022-08-09, "remove comandos de migração já executados"); `1896d92` (2022-05-17, `pacientes:criptografar`).
- **3 Es que falhou**: Estável. `UnificarSchemas` foi escrito para rodar uma vez e durou 8 semanas; é execução da decisão de schema único (Red Flag 5). O `pacientes:criptografar` permanece no repositório, mas é parte da criptografia de campo.

### N19: Evolução do `tenants:migrate` (progresso, seguir após falha, log de tempo por schema)
- **Evidência**: `6d40f5d` (2019-11-05), `827eee1` (2020-12-02), `d2bbdab` (2022-04-20, ação do postmortem `docs/postmortems/2022-04-12-deploy-travado.md`).
- **3 Es que falhou**: Estrutural. São ajustes do comando de uma decisão maior, o schema por clínica (Red Flag 5), em 1 arquivo cada. Ficam em "Análise de Impacto" de [ADR-005](ADR-005-schema-postgres-por-clinica-com-search-path.md).

## Módulo LEMBRETES

### N01: Correção do fuso dos lembretes ("agora" calculado em PHP no fuso da clínica)
- **Evidência**: `81c9949` (2022-11-08, "fix: lembretes saindo 3h adiantados"); `contexto/slack/geral.md` 2022-11-08 21:12 a 23:45 (diagnóstico de Juliana: comparação em UTC). Origem do bug: `827b1b7` (2022-06-28, "refactor: remove schema por clínica"), cuja reescrita do comando usou `now()` do Postgres, em UTC. Ligação com D06 (schema único, [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). Depois, `e3b2252` (2025-01-21) acrescentou `Tenant::agora()`.
- **3 Es que falhou**: Estrutural. É correção de bug em 2 arquivos (o comando e seu teste), sem mudar a forma como o sistema é construído (Red Flag 4); o aprendizado (usar o fuso de cada clínica, não o `now()` do banco) entra nas Notas Adicionais de D09 e D06. Também falha em Estável como "decisão": é um conserto pontual, não uma escolha mantida.

### N02: Timeout, tries e backoff do job de lembrete (`$timeout=30`, `$tries=3`, `$backoff=[30,120,300]`; worker `--tries=3 --timeout=60`; `retry_after` 90)
- **Evidência**: `83763e2` (2024-03-12, "chore: ajusta timeout, tries e backoff dos jobs", 2 arquivos: o job e `docker-compose.yml`); `contexto/slack/arquitetura.md` 2024-03-12 09:50 a 10:01 (Twilio instável, jobs presos e repetidos, causa: timeout do job 120 s contra 60 s do worker). `retry_after` 90 vem do skeleton (`c5c258b`), não de decisão.
- **3 Es que falhou**: Estrutural, por Red Flag 5 (granular): são parâmetros da estratégia de resiliência da fila de D09, em 2 arquivos e reversíveis em minutos. Decisão: consolidar como emenda em [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) (seção "Emenda N02"), onde ficam o porquê e a regra "timeout do job menor que o do worker, menor que `retry_after`". Se o time quiser, é a candidata a promover a ADR própria caso a política de retentativa vire contrato (por exemplo, idempotência do SMS).

## Módulo API

### N20: Funcionalidades e correções da API v1 (paginação, 409 em conflito, reagendamento, dados do profissional, 404 ao cancelar de outro paciente, push notification, fuso, bloqueios)
- **Evidência**: `1cd87ff` (2021-07-13, paginação), `7be0a67` (2021-04-06, 409), `5da94bb` (2021-10-05), `a00525b` (2022-03-15), `0ff7246` (2022-11-22), `70931e1` (2023-02-07), `09c6423` (2024-01-16, reagendamento), `c982411` (2024-10-08), `9b91cf8` (2025-06-10); Slack #arquitetura 2021-11-03 15:30 (push notification, sem commit em `main`).
- **3 Es que falhou**: Estrutural. São regras de negócio e correções de endpoints (Red Flag 2), em 1 a 2 arquivos cada, e evoluem o contrato dentro da v1. Entram só como histórico em [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md).

### N14: GraphQL e app em React Native previstos em `docs/ARQUITETURA.md`
- **Evidência**: `docs/ARQUITETURA.md`, Próximos passos (`fd9a487`, 2019-06-14; última edição `dd800dc`, 2019-07-03). Nenhum commit nem código usa GraphQL.
- **3 Es que falhou**: Estrutural. Proposta nunca executada: não há estrutura no sistema. Registrada como divergência nos dois ADRs potenciais de API em CROSS (equivale ao N14 do mapping).

### N03: Extração do serviço de disponibilidade (`app/Agenda/Disponibilidade.php`), usado pela API
- **Evidência**: `e3b2252` (2025-01-21), `a09664a` (2025-01-23), `8cd4f7d` (2025-02-18, "horários livres usam o serviço de disponibilidade"). Nenhum rastro em `contexto/`.
- **3 Es que falhou**: Evidente. Refatoração interna sem motivo registrado nem alternativas; ninguém precisaria do "porquê" além do nome da classe (mesmo N03 do mapping). **Needs Input:** motivo da extração e alternativas consideradas; nenhuma fonte registra.
- **Complemento (módulo AGENDA)**: reavaliada, sem fato novo. `app/Agenda/Disponibilidade.php` (1 commit em `main`, `e3b2252`) é usada por `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php` e `app/Models/Profissional.php`. Nada em `contexto/`, `docs/ARQUITETURA.md` ou `docs/postmortems/` cita o serviço. **Needs Input:** por que a disponibilidade foi extraída em 2025 e que alternativas existiam. A divergência com `docs/ARQUITETURA.md` ("separar a agenda num microsserviço em 2020", nunca feito) já está registrada em `mapping.md`.

## Módulo ANEXOS

### N23: Troca do emulador de S3 em dev (minio por `adobe/s3mock`) e `endpoint_publico`
- **Evidência**: `72295a3` (2021-08-10, `minio/minio` e `minio/mc` no compose); `1eec607` (2021-08-11, `endpoint_publico` em `config/filesystems.php` e `AWS_PUBLIC_ENDPOINT` para a URL assinada alcançável pelo navegador); `23ac85a` (2025-07-08, "bucket criado na subida do s3 local", troca para `adobe/s3mock:4.7.0`); Slack #arquitetura 2021-08-10 11:12 ("minio no compose de dev").
- **3 Es que falhou**: Estrutural. O emulador representa o S3 de produção, então é evidência da decisão de usar S3 (registrada em [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)), e a troca de um emulador local é reversível em dias (Red Flag 4). **Needs Input:** por que o minio foi trocado por `adobe/s3mock`; a mensagem de `23ac85a` não diz.

### N24: Comando `anexos:migrar-para-s3`
- **Evidência**: `220dd2e` (2021-08-12, `app/Console/Commands/MigrarAnexosParaS3.php`), `d7a7363` (2022-08-09, "remove comandos de migração já executados"); Slack 2021-08-12 11:40 e 2021-08-18 08:50 (cerca de 41 mil arquivos).
- **3 Es que falhou**: Estável. Escrito para rodar uma vez e removido em 12 meses; é execução da decisão do S3 (Red Flag 5), com o resultado descrito em "Análise de Impacto" daquele potential ADR.

### N25: Regras de validação do upload (máx. 10 MB; pdf, jpg, jpeg, png, txt)
- **Evidência**: `33e9bfb` (2019-06-07, `max:10240|mimes:pdf,jpg,jpeg,png,txt` em `AnexoController::store`), mantida em `9e96e89` (2023-07-13).
- **3 Es que falhou**: Estrutural. Regra de validação de um endpoint (Red Flags 2 e 3), em 1 arquivo, alterável em minutos. Sem rastro de motivo.

### N26: Convenção do caminho do objeto (`tenants/{id}/agendamentos/{id}/{uuid}.ext`) e validade de 10 minutos da URL
- **Evidência**: `1eec607` (2021-08-11, `ArmazenamentoAnexos` com `VALIDADE_MINUTOS = 10`); `827b1b7` (2022-06-28, `tenant_id` do agendamento no caminho); Slack 2021-08-10 11:05 ("expirando em poucos minutos").
- **3 Es que falhou**: Estrutural, por Red Flag 5 (granular): são parâmetros da decisão de usar S3 com URL pré-assinada e ficam nela. **Needs Input:** por que 10 minutos; nenhuma fonte registra.

### N27: Configuração do bucket (bloqueio de acesso público, criptografia, role só com put/get)
- **Evidência**: Slack #arquitetura 2021-08-10 11:08 e 2021-08-12 10:15 ("bucket e role prontos em produção"). Nenhum arquivo no repositório (sem infra-as-code).
- **3 Es que falhou**: Estrutural. Não existe no código; é parte da decisão de S3 com arquivo nunca público (Red Flag 5) e está nos Rastros dela. **Needs Input:** nome do bucket e política reais de produção, não registrados.

### N32: Anexos no disco local do servidor (pasta storage/app/anexos), download pelo Laravel (D15)
- **Evidência**: `33e9bfb` (2019-06-07, "upload de anexos no agendamento": disco `anexos` com driver `local` em `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`); `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14), seção Anexos, que descreve o código depois de pronto. Substituído por `1eec607` (2021-08-11); disco removido em `d7a7363` (2022-08-09). Nenhuma discussão em `contexto/` antes de 2021-08-10.
- **3 Es que falhou**: Evidente. Mesmo critério de N28 (sessão em arquivo): é o armazenamento padrão do Laravel, sem escolha, alternativa nem motivo registrados. Chegou a ter potential ADR próprio na Fase 2 (score 95, `consider`) e foi descartado no checkpoint com o usuário (2026-12-07). O problema que ele causou e a troca estão registrados como estado anterior em [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md). **Needs Input:** se algum outro armazenamento foi considerado em 2019.

## Módulo PAINEL

### N28: Sessão do painel em arquivo (`storage/framework/sessions`), padrão do Laravel (D17)
- **Evidência**: `c5c258b` (2019-04-01, `config/session.php` padrão e `storage/framework/sessions/.gitignore`); `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14), seção Autenticação ("A sessão é a padrão do Laravel, em arquivo"). Substituída por `4e96d46` (2021-08-17). Nenhuma discussão em `contexto/`.
- **3 Es que falhou**: Evidente. É o padrão do framework: não há escolha, alternativas nem motivo registrados, e ninguém precisa do "porquê" de um valor que ninguém decidiu. Foi estável (28 meses) e só virou problema com a segunda instância. Entra como estado anterior em [ADR-012](ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md).

### N29: Telas, layout e CSS do painel (`resources/views/layouts/painel.blade.php`, `public/css/painel.css`)
- **Evidência**: `5a498bb` (2019-04-04, layout base), `d35a471` (2019-06-28), `6bf72e2` (2020-11-04), `034da54` (2025-08-12, "ajustes de layout no painel"). Nenhum rastro em `contexto/`.
- **3 Es que falhou**: Estrutural. É apresentação/UI sem efeito sobre como o sistema é construído (Red Flag 4); a decisão estrutural (Blade sem front separado) está em [ADR-003](ADR-003-monolito-laravel-blade-sem-frontend-separado.md).

### N30: Controllers e telas de agenda, agendamento, paciente, profissional e lista de espera
- **Evidência**: `8859caf` (2019-04-10), `f29ed12` (2019-04-16), `0c9512e` (2019-04-23), `7af58ab` (2023-08-08), `9a2bd0e` (2023-08-10), `92c28b7` (2023-10-17), `3f24942` (2023-11-14).
- **3 Es que falhou**: Estrutural. São regras de negócio e telas CRUD (Red Flag 2), sem estilo arquitetural próprio. Mesmo grupo de N12 do `mapping.md`.

### N31: Login do painel por e-mail e senha, com papéis admin, recepção e profissional
- **Evidência**: `4cef92a` (2019-04-08, "login do painel"); `docs/ARQUITETURA.md`, seção Autenticação; `app/Models/User.php` (`PAPEL_ADMIN`, `PAPEL_RECEPCAO`, `PAPEL_PROFISSIONAL`).
- **3 Es que falhou**: Evidente. É o scaffold de autenticação do Laravel adaptado (o commit apenas remove registro e recuperação de senha do skeleton), sem discussão nem alternativa registrada; os papéis batem com o código e são regra de negócio (Red Flag 2). **Needs Input:** por que não há cadastro público nem recuperação de senha; os rastros não dizem.

## Módulo AGENDA

### N05: Evento `AgendamentoStatusAlterado` com listeners de log e de lista de espera
- **Evidência**: `8aad4ed` (2022-10-04, cria `app/Events/AgendamentoStatusAlterado.php` e o dispara de `app/Models/Agendamento.php`), `9c5c3ab` (2022-10-06, `app/Listeners/RegistrarMudancaDeStatus.php` e registro em `app/Providers/EventServiceProvider.php`), `3f24942` (2023-11-14, `app/Listeners/AvisarListaEspera.php`). Nenhum rastro em `contexto/`, `docs/ARQUITETURA.md` ou `docs/postmortems/`.
- **3 Es que falhou**: Evidente. O evento é síncrono (sem `ShouldQueue`), com 2 listeners em 3 arquivos, e não há discussão, motivo nem alternativa registrados; o conteúdo do `AvisarListaEspera` é regra de negócio da lista de espera (Red Flag 2), que apenas grava `avisado_em` e um log. Também falha em Estrutural (Red Flag 4): é um uso padrão do mecanismo de eventos do Laravel, localizado no módulo. **Needs Input:** por que se adotou um evento de domínio em 2022 e se havia plano de notificar a lista de espera por canal real; os rastros não dizem.

### N12: Regras de negócio da agenda (teleconsulta, lista de espera, feriados, bloqueios, convênio, relatório de faltas, status faltou/realizado)
- **Evidência**: `594b7f2` (2019-05-28, bloqueios), `20ed8e7` (2019-10-16, feriados), `fc66a73` (2020-10-07, status faltou e realizado), `e28ebbc` (2020-03-24, teleconsulta), `bc6e413` (2022-04-11, convênio), `c9c0c54` (2024-02-08, relatório de faltas), `7af58ab` (2023-08-08, lista de espera). Nenhum rastro em `contexto/`.
- **3 Es que falhou**: Estrutural. São regras e funcionalidades de negócio (Red Flag 2), cada uma em poucos arquivos, sem estilo arquitetural próprio. Mesmo grupo de N30 (PAINEL).
