# Decisões arquiteturais da Horalis

Estas são as decisões arquiteturais da Horalis reconstruídas a partir do código, do histórico do git e dos rastros exportados em `contexto/` (atas, e-mail da DPO, Slack), em `docs/ARQUITETURA.md` e em `docs/postmortems/`. São 15 ADRs, de 2019-04-02 a 2023-09-12: 12 vigentes (Accepted) e 3 substituídas por decisões posteriores (Superseded). Cada ADR cita os commits e arquivos em que se apoia; onde as fontes não dizem o porquê ou as alternativas, a ADR traz **Needs Input** em vez de uma resposta, e onde as fontes discordam sobre o motivo, a ADR registra a divergência e a fonte adotada.

## Linha do tempo

| Nº | Título | Status | Data | Arquivo |
|---|---|---|---|---|
| ADR-001 | Hospedagem em uma VPS única, com deploy por script | Superseded | 2019-04-02 | [ADR-001-hospedagem-em-vps-unica-com-deploy-sh.md](ADR-001-hospedagem-em-vps-unica-com-deploy-sh.md) |
| ADR-002 | Lembrete de consulta por comando agendado no cron com envio síncrono | Superseded | 2019-04-02 | [ADR-002-lembrete-sincrono-por-comando-no-cron.md](ADR-002-lembrete-sincrono-por-comando-no-cron.md) |
| ADR-003 | Monólito Laravel com telas renderizadas em Blade, sem front-end separado | Accepted | 2019-04-02 | [ADR-003-monolito-laravel-blade-sem-frontend-separado.md](ADR-003-monolito-laravel-blade-sem-frontend-separado.md) |
| ADR-004 | PostgreSQL como banco relacional | Accepted | 2019-04-02 | [ADR-004-postgresql-como-banco-relacional.md](ADR-004-postgresql-como-banco-relacional.md) |
| ADR-005 | Isolamento por clínica com um schema PostgreSQL por clínica | Superseded | 2019-04-02 | [ADR-005-schema-postgres-por-clinica-com-search-path.md](ADR-005-schema-postgres-por-clinica-com-search-path.md) |
| ADR-006 | Fila Redis com worker dedicado e um job por lembrete | Accepted | 2020-02-12 | [ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) |
| ADR-007 | Interface de canal plugável para lembretes e SMS via Twilio no lugar do e-mail | Accepted | 2020-03-10 | [ADR-007-interface-canal-lembrete-e-sms-twilio.md](ADR-007-interface-canal-lembrete-e-sms-twilio.md) |
| ADR-008 | Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT | Accepted | 2021-02-17 | [ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md](ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md) |
| ADR-009 | API REST versionada na URL dentro do monólito, para o app do paciente | Accepted | 2021-02-17 | [ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md) |
| ADR-010 | Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner) | Accepted | 2021-06-07 | [ADR-010-migracao-da-vps-para-aws.md](ADR-010-migracao-da-vps-para-aws.md) |
| ADR-011 | Anexos no S3 com URL pré-assinada de curta duração | Accepted | 2021-08-10 | [ADR-011-anexos-no-s3-com-url-pre-assinada.md](ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| ADR-012 | Sessão e cache no Redis para a aplicação rodar em mais de uma instância | Accepted | 2021-08-10 | [ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md](ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md) |
| ADR-013 | Criptografia de campo para CPF e notas clínicas, com hash para busca por CPF | Accepted | 2022-05-04 | [ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md](ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md) |
| ADR-014 | Schema único com coluna de tenant e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-014-schema-unico-com-tenant-id-e-escopo-global.md](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| ADR-015 | WhatsApp (Cloud API da Meta, direto) como canal principal de lembrete, com fallback para SMS e opt-in | Accepted | 2023-09-12 | [ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) |

## Relações

```mermaid
graph LR
    A001["ADR-001: Hospedagem em uma VPS única, com deploy por script"]
    A002["ADR-002: Lembrete de consulta por comando agendado no cron com envio síncrono"]
    A003["ADR-003: Monólito Laravel com telas renderizadas em Blade, sem front-end separado"]
    A004["ADR-004: PostgreSQL como banco relacional"]
    A005["ADR-005: Isolamento por clínica com um schema PostgreSQL por clínica"]
    A006["ADR-006: Fila Redis com worker dedicado e um job por lembrete"]
    A007["ADR-007: Interface de canal plugável para lembretes e SMS via Twilio no lugar do e-mail"]
    A008["ADR-008: Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT"]
    A009["ADR-009: API REST versionada na URL dentro do monólito, para o app do paciente"]
    A010["ADR-010: Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner)"]
    A011["ADR-011: Anexos no S3 com URL pré-assinada de curta duração"]
    A012["ADR-012: Sessão e cache no Redis para a aplicação rodar em mais de uma instância"]
    A013["ADR-013: Criptografia de campo para CPF e notas clínicas, com hash para busca por CPF"]
    A014["ADR-014: Schema único com coluna de tenant e escopo global na aplicação"]
    A015["ADR-015: WhatsApp (Cloud API da Meta, direto) como canal principal de lembrete, com fallback para SMS e opt-in"]
    A010 -->|supersedes| A001
    A006 -->|supersedes| A002
    A014 -->|supersedes| A005
    A005 -->|depends on| A004
    A015 -->|amends| A007
    A007 -->|depends on| A006
    A008 ---|relates to| A009
    A008 ---|relates to| A014
    A009 -->|depends on| A003
    A011 -->|depends on| A010
    A011 ---|relates to| A012
    A012 -->|depends on| A006
    A012 -->|depends on| A010
    A014 -->|depends on| A013
    A015 -->|depends on| A006
```

Legenda: `supersedes` = a decisão de origem substituiu a de destino; `amends` = emendou; `depends on` = depende; `relates to` = relacionada (sem direção).

## Candidatos avaliados que não viraram ADR

Pela regra dos 3 Es, uma decisão só vira ADR se for **Estrutural** (muda a forma como o sistema é construído), **Evidente** (houve escolha, com motivo ou alternativa que alguém precisaria conhecer) e **Estável** (não foi só um passo provisório). Os itens abaixo foram avaliados e ficaram de fora; o detalhe de cada um, com todas as evidências, está em [candidatos-descartados.md](candidatos-descartados.md).

| Candidato | Evidência | Regra dos 3 Es: por que ficou de fora |
|---|---|---|
| Upgrades de Laravel e PHP (6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; Slack #arquitetura 2023-07-05 | Não é Estrutural: manutenção do mesmo framework da ADR-003, sem mudar a forma do sistema |
| Versões de PostgreSQL e Redis no compose (11 → 13 → 15 → 16; Redis 7) | `ea99585`, `3962b4f`, `c83bd4a` | Não é Estrutural: troca de versão da mesma tecnologia (ADR-004 e ADR-006) |
| php-cs-fixer trocado por Pint | `d747518`, `d179407`, `97ab0bf`; Slack #geral 2023-01-10 | Não é Estrutural: ferramenta de estilo de código, reversível em dias |
| Compressão gzip no nginx | `239b90b` | Não é Estrutural: ajuste de configuração do servidor web em 2 arquivos; também sem motivo registrado |
| Tags fixas de imagem, banco `horalis_test` e entrypoint que aguarda o Postgres | `989d7cc`, `5bedfc9`, `eff7ee9`; Slack #arquitetura 2025-03-11 | Não é Estrutural: detalhes do ambiente de desenvolvimento, sem efeito em produção |
| Mailhog no compose de desenvolvimento | `c5c258b`, `9ca4b39` | Não é Estrutural: ferramenta do compose de desenvolvimento para capturar e-mails (`docs/ARQUITETURA.md`, seção Infraestrutura) |
| `composer.lock` passa a ser versionado | `40d1dc9`; Slack #arquitetura 2023-07-05 | Não é Estrutural: detalhe de build, reversível em minutos |
| Fuso e idioma padrão (America/Sao_Paulo, pt_BR) | `9657955` | Não é Estrutural: valor de configuração, sem estratégia nem discussão |
| Rota de health check, log em stderr e log diário | `3f8c39d`, `69b2887`, `abd9fdd` | Não é Estrutural: consequências da migração para a AWS (ADR-010), 1 a 2 arquivos cada |
| Sentry para erros | `2bc64ae`, `4e03756`; postmortem 2022-04-12 | Não é Estrutural: SDK configurado por uma variável de ambiente, trocável em dias; nenhuma fonte registra o porquê da escolha |
| Correção do fuso dos lembretes ("agora" no fuso da clínica) | `81c9949`; Slack #geral 2022-11-08 | Não é Estrutural nem Estável como decisão: correção de bug em 2 arquivos (o bug nasceu em `827b1b7`) |
| Timeout, tentativas e backoff do job de lembrete | `83763e2`; Slack #arquitetura 2024-03-12 | Não é Estrutural: parâmetros da estratégia de resiliência da fila, registrados como evolução na ADR-006 |
| Alternativas de tenancy (migração paralela, banco por clínica, Row Level Security) | `contexto/atas/2022-05-20-reuniao-tenancy.md` | Não é Estrutural: nunca foram implementadas; estão como opções consideradas na ADR-014 |
| Busca de pacientes com Laravel Scout e Meilisearch (teste de duas semanas, revertido) | `a08461f`, `0494bd3`, `8629f57`; revertidos em `a9de541`, `307e564`, `c99efbb`; Slack #geral 2023-05-09 e 2023-06-06 | Não é Estável: aprovado como teste ("é teste. duas semanas e a gente decide") e revertido em 2023-06-06, 21 dias depois do primeiro commit. Também não é Estrutural no sistema atual: nada de Scout ou Meilisearch chegou ao HEAD, e a busca segue no PostgreSQL (ADR-004) |
| Identificação do tenant na API pelo cabeçalho `X-Clinica` | `827b1b7`, `9356b12`; Slack #arquitetura 2021-02-18 | Não é Estável: na forma pós-unificação durou 14 dias; registrada como divergência na ADR-014 |
| Comandos de migração de uso único (`UnificarSchemas`, `anexos:migrar-para-s3`) | `f60eb60`, `220dd2e`, `d7a7363` | Não é Estável: escritos para rodar uma vez e removidos; são execução das ADR-014 e ADR-011 |
| Evolução do `tenants:migrate` (progresso, seguir após falha, tempo por schema) | `6d40f5d`, `827eee1`, `d2bbdab` | Não é Estrutural: ajustes de um comando da ADR-005 |
| GraphQL e app em React Native previstos em 2019 | `docs/ARQUITETURA.md` (`fd9a487`, `dd800dc`) | Não é Estrutural: proposta nunca executada; a API real é REST (ADR-009) |
| Extração do serviço de disponibilidade | `e3b2252`, `a09664a`, `8cd4f7d` | Não é Evidente: refatoração interna sem motivo nem alternativa registrados |
| Troca do emulador de S3 em dev (minio por s3mock) | `72295a3`, `23ac85a` | Não é Estrutural: o emulador só representa o S3 da ADR-011; trocá-lo é reversível em dias |
| Validação do upload (10 MB; pdf, jpg, png, txt) | `33e9bfb`, `9e96e89` | Não é Estrutural: regra de validação de um endpoint |
| Caminho do objeto no S3 e validade de 10 minutos da URL | `1eec607`, `827b1b7` | Não é Estrutural: parâmetros da ADR-011 |
| Configuração do bucket (bloqueio público, criptografia, role mínima) | Slack #arquitetura 2021-08-10 e 2021-08-12 | Não é Estrutural: não existe no repositório; faz parte da ADR-011 |
| Anexos no disco local do servidor | `33e9bfb`, `1eec607`; `docs/ARQUITETURA.md` (`fd9a487`) | Não é Evidente: era o armazenamento padrão do Laravel, sem escolha registrada; descrito como estado anterior na ADR-011 |
| Sessão do painel em arquivo | `c5c258b`, `4e96d46`; `docs/ARQUITETURA.md` (`fd9a487`) | Não é Evidente: padrão do framework, ninguém escolheu; descrito como estado anterior na ADR-012 |
| Login do painel por e-mail e senha, com papéis | `4cef92a`; `app/Models/User.php` | Não é Evidente: scaffold do Laravel adaptado, sem alternativa registrada |
| Evento de mudança de status com listeners (log, lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é Evidente nem Estrutural: mecanismo padrão do framework em 3 arquivos, sem motivo registrado |
| Funcionalidades e correções da API v1 (paginação, 409, reagendamento) | `1cd87ff`, `7be0a67`, `09c6423` | Não é Estrutural: regras de negócio dentro do contrato da ADR-009 |
| Regras de negócio da agenda (bloqueios, feriados, status, convênio, lista de espera) | `594b7f2`, `20ed8e7`, `fc66a73`, `bc6e413`, `7af58ab` | Não é Estrutural: funcionalidades de negócio, sem estilo arquitetural próprio |
| Telas, layout e controllers do painel | `5a498bb`, `6bf72e2`, `8859caf`, `034da54` | Não é Estrutural: UI e CRUD; a decisão estrutural (Blade) é a ADR-003 |

## Material de apoio nesta pasta

- [mapping.md](mapping.md): mapeamento do codebase e linha do tempo de decisões candidatas (fase 1 da investigação).
- [potential-adrs-index.md](potential-adrs-index.md) e [potential-adrs/done/](potential-adrs/done/): rascunhos de cada decisão (fase 2), dos quais saíram as ADRs.
- [candidatos-descartados.md](candidatos-descartados.md): avaliação completa dos candidatos que não viraram ADR.
