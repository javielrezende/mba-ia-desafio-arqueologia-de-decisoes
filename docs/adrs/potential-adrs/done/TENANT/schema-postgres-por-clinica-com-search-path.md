# ADR Potencial: Isolamento por clínica com um schema PostgreSQL por clínica (`search_path` no middleware)

**Módulo**: TENANT
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 135)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2019-04-02 (fonte: contexto/atas/2019-04-02-kickoff-tecnico.md)
**Janela da decisão**: 2019-04-02 (ata do kickoff, primeiro registro) até 2022-06-28 (`827b1b7`, remoção do schema por clínica). Primeiro commit: `3b304c1` (2019-05-06); a data da decisão vem da ata, que é anterior ao código.
**Situação no HEAD**: Substituída por [Schema único com `tenant_id` e escopo global](./schema-unico-com-tenant-id-e-escopo-global.md) (`827b1b7`, 2022-06-28)
**Categoria Step 0**: nenhuma das quatro universais; tratada como infraestrutura crítica de domínio (isolamento de dados de saúde sob a LGPD), base 70.

---

## Contexto de ADRs Existentes

Nenhum ADR formal em `docs/adrs/ADR-*.md` até esta rodada. Relacionada a [PostgreSQL como banco relacional](../CROSS/postgresql-como-banco-relacional.md) (o isolamento usa o recurso de schemas do Postgres).

## O Que Foi Identificado

No kickoff de 2019-04-02, a CEO trouxe a orientação do advogado da empresa: como o sistema guardaria dados de saúde (sensíveis pela LGPD), os dados de cada clínica deveriam ficar isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica a outra. Ficou decidido ("Decidido") um schema por clínica (`clinica_<slug>`), com as mesmas tabelas em cada um; a aplicação identifica a clínica pelo usuário logado e aponta para o schema certo a cada requisição. A tabela `tenants` e `users` ficam no schema `public`.

Foi implementada em maio de 2019: `3b304c1` (2019-05-06, "wip tenancy": `Tenant`, `GerenciadorSchemas`, tabela `tenants`), `7a4da6a` (2019-05-08, middleware `DefinirSchemaTenant` com `search_path` e migrations da clínica movidas para `database/migrations/tenant`), `797ec44` (2019-05-10, `tenants:migrate`) e `47031f4` (2019-05-17, `tenants:criar`). Funcionou de 2019 a junho de 2022; a conta cresceu de 3 clínicas para 380 (postmortem). Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas e deixou clínicas com erro 500 (postmortem de 2022-04-14, `a3612e0`). A reunião de 2022-05-20 avaliou o modelo e escolheu substituí-lo; o código foi removido em `827b1b7` (2022-06-28).

## Por Que Isto Pode Merecer um ADR

- **Impacto**: afetou toda a camada de dados, o middleware, os comandos de migração e criação de clínica, o deploy e o login da API (o app mandava o slug da clínica, Slack 2021-02-18).
- **Trade-offs**: isolamento físico forte (uma consulta esquecida não enxerga outra clínica, ata 2019) contra tempo de migration proporcional ao número de clínicas e estado misto no deploy (postmortem 2022-04-14: 380 x ~50 s; ata 2022-05-20).
- **Complexidade**: média; `search_path` por requisição, pasta de migrations separada, comando para migrar todos os schemas. Em 2019-04-02 Rafael já previa a necessidade de "um jeito de rodar as migrations em todos os schemas".
- **Conhecimento do Time**: quem for ler o histórico de migrations (`database/migrations/tenant` virou `database/migrations`) e entender por que há comandos e testes legados precisa deste contexto.
- **Implicações Futuras**: a decisão foi desfeita; o porquê da substituição é o aprendizado (curva de custo linear no número de clínicas, que ninguém percebeu: "em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos").
- **Contexto Temporal**: vigente por 3 anos e 2 meses (2019-05 a 2022-06).

## Evidências no Codebase

Os arquivos abaixo foram removidos do HEAD; os caminhos são os do commit indicado.

### Arquivos-Chave
- `app/Tenancy/GerenciadorSchemas.php` (criado em `3b304c1`, ampliado em `7a4da6a`, removido em `827b1b7`): `CREATE SCHEMA`, `migrar` com `--path=database/migrations/tenant`, `usar` troca o schema da conexão.
- `app/Http/Middleware/DefinirSchemaTenant.php` (criado em `7a4da6a`, removido em `827b1b7`): `Tenant::findOrFail($request->user()->tenant_id)` e `$this->schemas->usar($tenant)`.
- `app/Console/Commands/TenantsMigrate.php` (`797ec44`, alterado em `6d40f5d`, `827eee1`, `d2bbdab`; removido em `827b1b7`).
- `app/Console/Commands/CriarTenant.php` (`47031f4`, removido em `827b1b7`).
- `database/migrations/tenant/*` (migrations movidas em `7a4da6a`; devolvidas a `database/migrations` em `08fab1a`, 2022-06-09).
- [`database/migrations/2019_05_06_140000_create_tenants_table.php`](../../../../../database/migrations/2019_05_06_140000_create_tenants_table.php) - tabela `tenants` (no HEAD sem a coluna `schema`).
- [`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`](../../../../../database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php) - remove a coluna `schema` (`827b1b7`).
- [`docs/ARQUITETURA.md`](../../../../ARQUITETURA.md), seção "Banco de dados e clínicas" - única descrição escrita do modelo (desatualizada: ainda descreve o schema por clínica).

### Evidência de Código
```php
// app/Tenancy/GerenciadorSchemas.php (7a4da6a)
public function usar(Tenant $tenant)
{
    $this->atual = $tenant;
    $this->trocarSchema([$tenant->schema, 'public']);
}
```

### Análise de Impacto
- Introduzido: 2019-05-06 (`3b304c1`); schema e middleware em 2019-05-08 (`7a4da6a`).
- Modificado: `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `6d40f5d` (2019-11-05, progresso), `827eee1` (2020-12-02, segue se um schema falhar), `d2bbdab` (2022-04-20, tempo por schema, ação do postmortem).
- Substituído e removido: `827b1b7` (2022-06-28, "remove schema por clínica"), com `08fab1a` (2022-06-09) e `f60eb60` (2022-06-14) preparando a migração.
- Afeta: todos os models de clínica, o middleware, 2 comandos Artisan, as migrations de tabela de clínica, o login da API e o deploy.
- Temas dos commits: "schema por clinica", "search_path", "tenants:migrate segue se um schema falhar", "registra no log o tempo de cada schema".

### Alternativas (observável)
- Banco único com coluna `clinica_id` em cada tabela e filtro nas consultas: **descartada** no kickoff, "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata 2019-04-02, seção 3).
- Observação: a alternativa descartada em 2019 é, na essência, a que foi adotada em 2022 (com escopo global automático e criptografia de campo), ver o ADR substituto.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Isolar dados de saúde entre clínicas por orientação do advogado (ata 2019-04-02). [NEEDS INPUT: o texto da orientação do advogado (Dr. Otávio) não está nas fontes; só o resumo de Helena na ata.]
- Por que esta abordagem foi escolhida? Pelo risco de vazamento por filtro esquecido (ata). [NEEDS INPUT: outras alternativas além de `clinica_id` (por exemplo banco por clínica) não aparecem na ata de 2019.]
- Que alternativas foram consideradas? Só `clinica_id` (ata). [NEEDS INPUT: demais.]
- Qual era a expectativa de crescimento em 2019? [NEEDS INPUT: a ata cita 3 clínicas parceiras; o número esperado de clínicas e o limite em que o modelo deixaria de servir não foram registrados.]
- Quais foram as consequências? Migration linear no número de clínicas e estado misto em deploy (postmortem 2022-04-14), levando à substituição.
- Houve algum vazamento entre clínicas enquanto vigorou? O postmortem diz só que no incidente de 2022-04-12 "não houve perda nem vazamento de dados". [NEEDS INPUT: não há registro sobre o restante do período.]

## ADRs Potenciais Relacionados
- superseded by: [Schema único com `tenant_id` e escopo global](./schema-unico-com-tenant-id-e-escopo-global.md). Evidência: `827b1b7` (2022-06-28); ata 2022-05-20.
- relates to: [PostgreSQL como banco relacional](../CROSS/postgresql-como-banco-relacional.md) (schemas são recurso do Postgres).
- relates to: [Migração da VPS para a AWS](../CROSS/migracao-da-vps-para-aws.md) (o postmortem de 2022 roda os 380 schemas no RDS).

## Rastros
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 "Dados das clínicas e LGPD": orientação do advogado; "Decidido: isolamento por um schema por clínica ... `clinica_<slug>`"; alternativa `clinica_id` descartada por risco de vazamento; Rafael fica com migrations em todos os schemas e criação de schema. Seção 5: "middleware de identificação da clínica e comando para migrar todos os schemas até 10/05".
- `docs/ARQUITETURA.md`, "Banco de dados e clínicas": descrição do `search_path`, `database/migrations/tenant`, `tenants:migrate`, `tenants:criar`; "O isolamento por schema existe por causa da LGPD ... Essa foi a orientação do advogado da empresa."
- `contexto/slack/arquitetura.md` 2019-05-14 10:07 e 10:09: middleware setando o `search_path`, `tenants:migrate` rodando; 2020-02-12 10:16 (a dúvida de em qual schema ficaria a tabela `jobs`, um dos motivos para descartar a fila em banco); 2021-02-18 15:12 e 15:20 (token do app no schema da clínica; `X-Clinica` para ajustar o `search_path`).
- `docs/postmortems/2022-04-12-deploy-travado.md`: causa raiz (migration por schema em sequência, 380 schemas, ~5h30) e ação "Avaliar o modelo de multi-tenancy".
- `contexto/slack/arquitetura.md` 2022-04-12 10:18 e 10:19; 2022-04-20 11:30 (log do tempo por schema).
- `contexto/atas/2022-05-20-reuniao-tenancy.md`: avaliação que substituiu o modelo.

## Divergências entre Fontes
- Data: a ata de 2019-04-02 pede o middleware e o comando de migração "até 10/05"; os commits `7a4da6a` (2019-05-08) e `797ec44` (2019-05-10) cumprem o prazo. Sem divergência de motivo.
- `docs/ARQUITETURA.md` (atualizado em `dd800dc`, 2019-07-03) ainda descreve o schema por clínica como vigente, enquanto o código a removeu em `827b1b7` (2022-06-28). A documentação nunca foi atualizada.
- O Slack 2021-02-18 15:20 diz que o app manda o slug no login e no header `X-Clinica`; a ata de 2019 só diz "pelo usuário logado". Não é conflito, é extensão para a API (ver o ADR substituto, que trata da identificação do tenant na API).

## Notas Adicionais
- Data da Decisão pela ata (2019-04-02), anterior ao primeiro commit (`3b304c1`, 2019-05-06).
- `docs/ARQUITETURA.md` não menciona alternativa, só a justificativa.
- Pontuação: base 70 (infraestrutura crítica de domínio) + escopo 20 + custo de mudança 20 (a troca levou de 2022-04-14 a 2022-06-28, mais as migrações de dados) + conhecimento 25 = 135. Sem a base de Step 0 ficaria em 65 (abaixo de 75); a classificação como infraestrutura crítica de domínio é um julgamento.
