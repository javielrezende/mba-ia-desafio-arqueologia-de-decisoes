# Índice de ADRs Potenciais

## Progresso da Análise

### Módulos Analisados
- **CROSS**: Decisões Transversais - 2026-12-06 - 7 de alta prioridade (4 anteriores + 2 de API + 1 de ANEXOS), 0 de média prioridade (busca com Scout e Meilisearch descartada na revisão de 2026-12-24, N35)
- **TENANT**: Multi-tenancy e Proteção de Dados - 2026-12-06 - 3 de alta prioridade, 0 de média prioridade
- **LEMBRETES**: Lembretes de Consulta - 2026-12-06 - 3 de alta prioridade, 1 de média prioridade (e-mail como canal consolidado em `CanalLembrete` + SMS no checkpoint de 2026-12-07)
- **PAINEL**: Painel Web - 2026-12-06 - 1 de alta prioridade (sessão e cache no Redis), 0 de média prioridade
- **API**: API do App do Paciente - 2026-12-06 - 0 arquivos próprios; 2 decisões de Step 0 registradas em CROSS (alta prioridade)
- **ANEXOS**: Anexos de Agendamento - 2026-12-06 - 0 arquivos próprios (disco local descartado no checkpoint de 2026-12-07, N32); 1 decisão de Step 0 (S3) registrada em CROSS (alta prioridade)
- **AGENDA**: Agenda e Cadastros - 2026-12-06 - 0 arquivos próprios (N03, N05 e N12 avaliadas e descartadas; ver `candidatos-descartados.md`)

### Análise Pendente
Nenhuma.

## ADRs de Alta Prioridade (must-document/)

### Módulo: CROSS
| Título | Categoria | Score | Data da Decisão | Situação no HEAD | Arquivo |
|--------|-----------|-------|-----------------|------------------|---------|
| Monólito Laravel com telas em Blade, sem front-end separado | Arquitetura | 150 | 2019-04-02 | Vigente | [Link](./potential-adrs/done/CROSS/monolito-laravel-blade-sem-frontend-separado.md) |
| PostgreSQL como banco relacional | Tecnologia | 150 | 2019-04-02 | Vigente | [Link](./potential-adrs/done/CROSS/postgresql-como-banco-relacional.md) |
| Hospedagem em VPS única, deploy por `scripts/deploy.sh` | Arquitetura | 125 | 2019-04-02 | Substituída (`cad4e26`) | [Link](./potential-adrs/done/CROSS/hospedagem-em-vps-unica-com-deploy-sh.md) |
| Migração da VPS para a AWS | Arquitetura | 140 | 2021-06-07 | Vigente | [Link](./potential-adrs/done/CROSS/migracao-da-vps-para-aws.md) |
| API REST versionada na URL (`/api/v1`) dentro do monólito (origem: API) | Arquitetura | 130 | 2021-02-17 | Vigente | [Link](./potential-adrs/done/CROSS/api-rest-versionada-na-url-dentro-do-monolito.md) |
| Autenticação da API com Sanctum, token opaco por dispositivo, em vez de JWT (origem: API) | Segurança | 115 | 2021-02-17 | Vigente | [Link](./potential-adrs/done/CROSS/api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md) |
| Anexos no S3 com URL pré-assinada de curta duração (origem: ANEXOS) | Arquitetura | 110 | 2021-08-10 | Vigente | [Link](./potential-adrs/done/CROSS/anexos-no-s3-com-url-pre-assinada.md) |

### Módulo: TENANT
| Título | Categoria | Score | Data da Decisão | Situação no HEAD | Arquivo |
|--------|-----------|-------|-----------------|------------------|---------|
| Isolamento por clínica com um schema PostgreSQL por clínica | Arquitetura | 135 | 2019-04-02 | Substituída (`827b1b7`) | [Link](./potential-adrs/done/TENANT/schema-postgres-por-clinica-com-search-path.md) |
| Schema único com `tenant_id` e escopo global (`BelongsToTenant`) | Arquitetura | 145 | 2022-05-20 | Vigente | [Link](./potential-adrs/done/TENANT/schema-unico-com-tenant-id-e-escopo-global.md) |
| Criptografia de campo (`cpf`, `notas_clinicas`) e `cpf_hash` | Segurança | 120 | 2022-05-04 | Vigente | [Link](./potential-adrs/done/TENANT/criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md) |

### Módulo: LEMBRETES
| Título | Categoria | Score | Data da Decisão | Situação no HEAD | Arquivo |
|--------|-----------|-------|-----------------|------------------|---------|
| Fila Redis com worker dedicado e um job por lembrete (introdução do Redis) | Arquitetura | 125 | 2020-02-12 | Vigente (emendada por `83763e2`) | [Link](./potential-adrs/done/LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md) |
| WhatsApp (Cloud API direta) como canal principal, fallback SMS e opt-in | Arquitetura | 110 | 2023-09-12 | Vigente (emenda D11) | [Link](./potential-adrs/done/LEMBRETES/whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) |
| Interface `CanalLembrete` e SMS via Twilio no lugar do e-mail (inclui o e-mail como estado anterior) | Arquitetura | 100 | 2020-03-10 | Vigente (SMS agora fallback) | [Link](./potential-adrs/done/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md) |

### Módulo: PAINEL
| Título | Categoria | Score | Data da Decisão | Situação no HEAD | Arquivo |
|--------|-----------|-------|-----------------|------------------|---------|
| Sessão e cache no Redis, para mais de uma instância da aplicação | Arquitetura | 115 | 2021-08-10 | Vigente | [Link](./potential-adrs/done/PAINEL/sessao-e-cache-no-redis-para-multiplas-instancias.md) |

## ADRs de Média Prioridade (consider/)
### Módulo: LEMBRETES
| Título | Categoria | Score | Data da Decisão | Situação no HEAD | Arquivo |
|--------|-----------|-------|-----------------|------------------|---------|
| Lembrete por comando no cron com envio síncrono | Arquitetura | 95 | 2019-04-02 | Substituída (`d79772d`) | [Link](./potential-adrs/done/LEMBRETES/lembrete-sincrono-por-comando-no-cron.md) |

## Candidatos Descartados
Ver [candidatos-descartados.md](./candidatos-descartados.md).

## Resumo
- Alta prioridade: 14 ADRs
- Média prioridade: 1 ADR
- Total: 15 ADRs (faixa final: 8 a 16)
- Módulos analisados: 7 de 7

## Checkpoint com o usuário (2026-12-07)
- Fase 2 terminou com 18. Corte aprovado: (1) e-mail como canal de lembrete consolidado como "Estado anterior" em `must-document/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md` (a troca de canal foi decidida na mesma conversa de 2020-03-10 e o e-mail nunca foi discutido como escolha própria); (2) anexos no disco local descartado por falhar em "Evidente" (N32 em `candidatos-descartados.md`, mesmo critério de N28) e descrito como "Estado anterior" em `must-document/CROSS/anexos-no-s3-com-url-pre-assinada.md`.

## Revisão após a devolutiva (2026-12-24)
- A busca de pacientes com Scout e Meilisearch saiu da lista de ADRs: foi um teste de duas semanas, revertido em 2023-06-06, que nunca chegou ao estado atual do sistema; experimento descartado não é matéria de ADR. O rascunho foi removido e o candidato passou para `candidatos-descartados.md` (N35), por falhar em Estável. A ADR do WhatsApp passou de ADR-016 para ADR-015.
