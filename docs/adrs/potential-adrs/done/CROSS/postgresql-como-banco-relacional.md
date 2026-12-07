# ADR Potencial: PostgreSQL como banco relacional

**Módulo**: CROSS
**Categoria**: Tecnologia
**Prioridade**: Documentar Obrigatoriamente (Score: 150)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2019-04-02 (fonte: contexto/atas/2019-04-02-kickoff-tecnico.md)
**Janela da decisão**: 2019-04-01 (`c5c258b`, compose com `postgres:11`) até 2024-05-14 (`c83bd4a`, Postgres 16 no compose).
**Situação no HEAD**: Vigente (compose com `postgres:16.15-alpine`; em produção, RDS segundo o postmortem)
**Categoria Step 0**: 1 (serviço de infraestrutura)

---

## O Que Foi Identificado

O banco do Horalis é PostgreSQL desde o primeiro commit: `c5c258b` (2019-04-01) já traz o serviço `postgres:11` no `docker-compose.yml` e `pdo_pgsql` no Dockerfile. A ata do kickoff (2019-04-02, seção 2) registra apenas "Banco: Postgres (o Rafael já deixou configurado)", sem motivo nem alternativa. Em produção o banco ficou primeiro na VPS (`docs/ARQUITETURA.md`) e, depois da migração de 2021, em RDS (`docs/postmortems/2022-04-12-deploy-travado.md`, "Postgres gerenciado na AWS (RDS)").

O Postgres também sustenta decisões posteriores: o isolamento por schema por clínica com `search_path` (2019-05, depois substituído) e, a partir de 2022-06, o schema único com `tenant_id`. A versão do compose subiu quatro vezes: 13 (`ea99585`, 2022-01-18), 15 (`3962b4f`, 2023-04-11) e 16 (`c83bd4a`, 2024-05-14). As trocas de versão do banco são manutenção; o banco em si nunca mudou.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: todo o armazenamento, a estratégia de multi-tenancy (schemas e depois `tenant_id`) e a fila de lembretes (a alternativa `database` foi recusada por causa da carga sobre este banco) dependem dele.
- **Trade-offs**: [NEEDS INPUT: nenhuma fonte compara Postgres com outro banco.]
- **Complexidade**: média; recursos específicos (schemas, `search_path`) foram usados de 2019 a 2022.
- **Conhecimento do Time**: todos os módulos de dados.
- **Implicações Futuras**: Row Level Security foi avaliada e descartada em 2022-05-20 e pode ser revisitada (ata 2022-05-20, opção (c)).
- **Contexto Temporal**: estável há mais de 7 anos.

## Evidências no Codebase

### Arquivos-Chave
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviço `postgres` (`postgres:16.15-alpine`)
- [`config/database.php`](../../../../../config/database.php) - `'default' => env('DB_CONNECTION', 'pgsql')`, linhas 18 e 66
- [`.env.example`](../../../../../.env.example) - `DB_CONNECTION=pgsql`, `DB_HOST=postgres`
- [`docker/Dockerfile`](../../../../../docker/Dockerfile) - `docker-php-ext-install pdo_pgsql pgsql`
- [`docker/postgres/criar-banco-testes.sql`](../../../../../docker/postgres/criar-banco-testes.sql) - banco de testes (`5bedfc9`, detalhe de ambiente)

### Evidência de Código
```yaml
# docker-compose.yml (c5c258b, 2019-04-01)
  postgres:
    image: postgres:11
```

### Análise de Impacto
- Introduzido: 2019-04-01 (`c5c258b`)
- Modificado: versões em `ea99585` (2022-01-18, 13), `3962b4f` (2023-04-11, 15), `c83bd4a` (2024-05-14, 16); tag fixa em `989d7cc` (2025-11-18)
- Substituído ou removido: não
- Afeta: todos os módulos de dados; compose, Dockerfile e config
- Temas: "chore(infra)", upgrade de versão

### Alternativas (observável)
Nenhuma registrada. [NEEDS INPUT: que outros bancos foram considerados em 2019 e por que Postgres.]

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? [NEEDS INPUT: a ata só diz "Banco: Postgres (o Rafael já deixou configurado)".]
- Por que esta abordagem foi escolhida? [NEEDS INPUT: motivo não registrado.]
- Que alternativas foram consideradas? [NEEDS INPUT: nenhuma nas fontes.]
- Qual versão roda em produção? [NEEDS INPUT: o repositório só mostra a versão do compose de desenvolvimento (16); o RDS é citado em rastros sem versão.]
- Quais são as consequências de longo prazo? Schema por clínica deu origem ao incidente de 2022-04-12 (postmortem), mas a causa foi o modelo de tenancy, não o banco.

## ADRs Potenciais Relacionados
- relates to: [Monólito Laravel com Blade](./monolito-laravel-blade-sem-frontend-separado.md) (mesma ata, seção "Stack").
- relates to: Isolamento por schema por clínica e sua substituição por `tenant_id` (módulo TENANT, ainda não analisado). Evidência: ata 2019-04-02 seção 3; `827b1b7` (2022-06-28).
- relates to: [Migração da VPS para AWS](./migracao-da-vps-para-aws.md) (o banco passou para RDS).
- relates to: [Busca com Scout e Meilisearch](./busca-de-pacientes-com-scout-e-meilisearch.md): Slack 2023-06-06 10:32 ("a busca de hoje no banco dá conta").

## Rastros
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2: "Banco: Postgres (o Rafael já deixou configurado)".
- `docs/ARQUITETURA.md`, "Banco de dados e clínicas": "O banco é PostgreSQL."
- `contexto/slack/arquitetura.md`, 2020-02-12 10:15: Rafael recusa a fila em `database` porque pesaria "no Postgres, que já fica apertado na VPS de tarde".
- `docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura": "Postgres gerenciado na AWS (RDS), uma instância".
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, opção (c): RLS do Postgres descartada.
- `contexto/slack/arquitetura.md`, 2024-02-07 09:40: "atualização do RDS agendada pra quinta 22h".

## Divergências entre Fontes
- Dev x produção: `docker-compose.yml` usa `postgres:16.15-alpine`, mas o postmortem e o Slack falam em RDS, sem versão. Não há IaC no repositório.
- `docs/ARQUITETURA.md` diz "backup diário do banco feito pelo provedor"; a ata de 2019-04-02 e o Slack 2020-05-06 14:24 dizem que Rafael cuidava dos backups. As fontes divergem sobre quem fazia o backup.
- O commit `c5c258b` (2019-04-01) precede a ata (2019-04-02); a data da decisão segue a ata.

## Notas Adicionais
A migração de versão do banco (11 para 16) aparece apenas no compose de desenvolvimento; os commits não citam motivo.
