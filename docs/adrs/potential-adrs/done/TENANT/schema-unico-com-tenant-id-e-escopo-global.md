# ADR Potencial: Schema único com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`)

**Módulo**: TENANT
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 145)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2022-05-20 (fonte: contexto/atas/2022-05-20-reuniao-tenancy.md)
**Janela da decisão**: 2022-04-14 (`a3612e0`, postmortem que gerou a ação de avaliar o modelo) até 2024-09-10 (`e5cb391`, último commit da decisão: teste do middleware). A decisão em si é de 2022-05-20 (opção (d) "Escolhida"); a implementação vai de 2022-06-07 (`396964c`) a 2022-07-12 (`9356b12`).
**Situação no HEAD**: Vigente. Substitui [Schema Postgres por clínica](./schema-postgres-por-clinica-com-search-path.md).
**Categoria Step 0**: nenhuma das quatro universais; infraestrutura crítica de domínio (isolamento de dados de saúde sob a LGPD), base 75.

---

## Contexto de ADRs Existentes

Nenhum ADR formal em `docs/adrs/ADR-*.md` até esta rodada. Relacionada a [PostgreSQL como banco relacional](../CROSS/postgresql-como-banco-relacional.md).

## O Que Foi Identificado

Depois do deploy de 2022-04-12 (migration de 5h30 em 380 schemas, erro 500 para as clínicas ainda não migradas), a reunião de 2022-05-20 avaliou quatro opções e escolheu a (d), proposta por Rafael e Marcos: todas as tabelas de clínica ganham `tenant_id`, uma trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação, um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual para a requisição, e o `tenants:migrate` deixa de existir (volta a ser `php artisan migrate`). O motivo registrado na ata é o deploy: a migration roda uma vez, independente do número de clínicas, e não há mais estado misto.

Implementação em junho de 2022: `396964c` (2022-06-07, `TenantScope`, `TenantContext`, `BelongsToTenant` em 7 models), `e75b0d0` (2022-06-08, middleware `IdentificarTenant`), `08fab1a` (2022-06-09, `tenant_id` nas tabelas e migrations devolvidas a `database/migrations`), `f60eb60` (2022-06-14, `tenancy:unificar-schemas`), `f61f605` (2022-06-21, testes de isolamento), `827b1b7` (2022-06-28, remove o schema por clínica). A janela de migração em produção foi no sábado, com "contagens batendo em todas as tabelas" (Slack #arquitetura 2022-06-27 09:10). `9356b12` (2022-07-12) corrigiu a API para identificar o tenant pelo dono do token, e `d7a7363` (2022-08-09) removeu o comando de cópia, já executado.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: todos os models de clínica, API, painel, comandos agendados e jobs. O isolamento deixou de ser físico e passou a depender de um filtro da aplicação.
- **Trade-offs**: migration única e deploy sem estado misto (ata) contra o risco de uma consulta fugir do escopo (SQL cru, `DB::table`, `withoutGlobalScopes`) e mostrar outra clínica. Riscos e mitigações da ata: testes de isolamento e revisão obrigatória desses usos; condição da criptografia de campo (ver [D07](./criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md)).
- **Complexidade**: média. O escopo é no-op quando não há tenant definido (`TenantScope` só filtra `if ($contexto->ativo())`), o que vale para jobs, comandos e seeders.
- **Conhecimento do Time**: todo código novo que use `DB::table`, `withoutGlobalScopes` ou rode em worker precisa tratar o tenant manualmente (ver `EnfileirarLembretes`, que filtra `where('tenant_id', ...)` por conta própria).
- **Implicações Futuras**: a ata registra que RLS "pode ser revisitada se o time ganhar experiência" (Rafael).
- **Contexto Temporal**: estável há 4 anos e 5 meses (2022-06 a 2026-12).

## Evidências no Codebase

### Arquivos-Chave
- [`app/Tenancy/BelongsToTenant.php`](../../../../../app/Tenancy/BelongsToTenant.php) - registra `TenantScope` e preenche `tenant_id` no `creating`.
- [`app/Tenancy/TenantScope.php`](../../../../../app/Tenancy/TenantScope.php) - `where tenant_id` só se o contexto estiver ativo.
- [`app/Tenancy/TenantContext.php`](../../../../../app/Tenancy/TenantContext.php) - tenant atual da requisição (singleton registrado em `AppServiceProvider`).
- [`app/Http/Middleware/IdentificarTenant.php`](../../../../../app/Http/Middleware/IdentificarTenant.php) - tenant do usuário autenticado (`401` sem usuário, `403` sem tenant); alias `tenant` em `app/Http/Kernel.php`.
- [`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`](../../../../../database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php) - `tenant_id` em 7 tabelas (nullable, com índice); único `(tenant_id, email)` em `pacientes`.
- [`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`](../../../../../database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php)
- [`routes/web.php`](../../../../../routes/web.php) e [`routes/api.php`](../../../../../routes/api.php) - grupos `['auth', 'tenant']` e `['auth:sanctum', 'tenant']`.
- [`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`](../../../../../tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php), [`tests/Feature/Tenancy/IdentificarTenantTest.php`](../../../../../tests/Feature/Tenancy/IdentificarTenantTest.php), [`tests/CriaClinica.php`](../../../../../tests/CriaClinica.php).
- `app/Console/Commands/UnificarSchemas.php` (criado em `f60eb60`, removido em `d7a7363`; caminho como estava): cópia dos schemas para as tabelas do `public` preenchendo `tenant_id`, com `--tenant=`.
- `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (criado em `827b1b7`, removido em `9356b12`; caminho como estava).

### Evidência de Código
```php
// app/Tenancy/TenantScope.php (396964c)
if ($contexto->ativo()) {
    $builder->where($model->qualifyColumn('tenant_id'), $contexto->id());
}
```

### Análise de Impacto
- Introduzido: 2022-06-07 (`396964c`).
- Modificado: `e75b0d0` (2022-06-08), `08fab1a` (2022-06-09), `f60eb60` (2022-06-14), `f61f605` (2022-06-21), `827b1b7` (2022-06-28), `9356b12` (2022-07-12), `d7a7363` (2022-08-09), `97ab0bf` (2023-01-10, formatação), `e5cb391` (2024-09-10, teste do middleware).
- Substitui: schema por clínica, removido em `827b1b7` (2022-06-28).
- Afeta: 7 models de clínica mais `User` e `ListaEspera` (que usam `tenant_id`), 2 grupos de rotas, comandos e jobs.
- Temas: "escopo global", "isolamento entre clínicas", "tenant identificado pelo dono do token".
- Lacuna observável: `tenant_id` continua `nullable` no HEAD (nenhuma migration o torna `NOT NULL`). [NEEDS INPUT: se é intencional.]

### Alternativas (observável, ata 2022-05-20)
- (a) Manter schema por clínica com migrations em paralelo: **descartada**; só reduz o tempo (~50 min com 8 processos, no protótipo da Juliana), o tempo continua crescendo, o estado misto continua, e índices em paralelo podem derrubar o desempenho.
- (b) Um banco por clínica: **descartada**; piora migração e conexões (limite de conexões do RDS).
- (c) Schema único com Row Level Security: **descartada**; conflito com pool de conexões (risco de variável de sessão herdada) e ninguém do time domina RLS. Rafael: pode ser revisitada.
- Alternativa de 2019 (`clinica_id` filtrado na consulta) é a mesma essência da (d); em 2019 foi descartada pelo risco de vazamento (ata 2019-04-02).

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Tempo de migration crescente e estado misto no deploy (postmortem 2022-04-14; ata 2022-05-20).
- Por que esta abordagem foi escolhida? Migration única e sem estado misto (ata). [NEEDS INPUT: por que o `tenant_id` com escopo na aplicação e não RLS, além de "ninguém domina RLS" e do pool de conexões: não há medição nem prova de conceito registrada.]
- Que alternativas foram consideradas? (a), (b), (c) acima.
- Quais as consequências de longo prazo? [NEEDS INPUT: o RIPD foi atualizado? A ata lista "Avisar a Paula para atualizar o RIPD" como ação de Rafael, mas nenhuma fonte confirma que foi feito.] [NEEDS INPUT: houve queda de custo do RDS? Ver Divergências; o valor e o dimensionamento da instância não estão nas fontes.]
- Os jobs carregam o `tenant_id` no payload como a ata previu? O código não: ver Divergências.
- Quem revisa os usos de `withoutGlobalScopes`/`DB::table`? A ata exige revisão obrigatória. [NEEDS INPUT: não há mecanismo no repositório (lint, teste ou CODEOWNERS) além dos testes de isolamento.]

## ADRs Potenciais Relacionados
- supersedes: [Schema Postgres por clínica](./schema-postgres-por-clinica-com-search-path.md). Evidência: `827b1b7` (2022-06-28); ata 2022-05-20.
- depends on: [Criptografia de campo (`cpf`, `notas_clinicas`) e `cpf_hash`](./criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md). Evidência: ata 2022-05-20, "Condição para a migração" ("A unificação só começa depois que estiver em produção a criptografia de campos"); e-mail da DPO 2022-05-03, item 4.
- relates to: [PostgreSQL como banco relacional](../CROSS/postgresql-como-banco-relacional.md).
- relates to: [Migração da VPS para a AWS](../CROSS/migracao-da-vps-para-aws.md) (RDS, limite de conexões citado na ata).
- relates to: decisões dos módulos API (Sanctum, token por dispositivo, tenant pelo dono do token em `9356b12`) e LEMBRETES (jobs sem contexto de tenant), ainda não analisados.

## Rastros
- `contexto/atas/2022-05-20-reuniao-tenancy.md`: contexto (ação do postmortem), opções (a) a (d), escolha da (d), riscos, "Não foi motivo da escolha ... o motivo é o deploy", condição da criptografia e tabela de responsáveis.
- `docs/postmortems/2022-04-12-deploy-travado.md`: causa raiz e ação "Avaliar o modelo de multi-tenancy"; "Enquanto a avaliação ... migrations ... só entram em deploys feitos depois das 20h".
- `contexto/emails/2022-05-03-dpo-criptografia.md`: consulta sobre unificar a base e as condições da DPO (criptografia antes, testes de isolamento, RIPD, restringir acesso ao banco).
- `contexto/slack/arquitetura.md` 2022-05-20 12:30 (ata no Notion) e 2022-06-27 09:10 (janela de sábado concluída, contagens batendo).
- `contexto/slack/geral.md` 2023-10-17 15:00 a 15:05: Helena atribui a unificação à economia no RDS; Thiago confirma que a conta caiu.
- `contexto/slack/geral.md` 2022-11-08 21:55: "isso veio na reescrita do comando na unificação, em junho" (efeito colateral, tratado em LEMBRETES).
- `docs/ARQUITETURA.md`: desatualizado (descreve o modelo anterior).

## Divergências entre Fontes
1. **Motivo da escolha.**
   - Ata 2022-05-20: o motivo é o deploy (migration única, sem estado misto). A economia de RDS "**não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia"; foi "efeito colateral bem-vindo" citado por Thiago ("provavelmente dá para usar uma instância de RDS menor").
   - Slack #geral 2023-10-17 15:00 (Helena): "a unificação do banco foi pra economizar no RDS"; Thiago, 15:04: "sim, a conta caiu bastante depois disso".
   - **Adotada: a da ata (deploy).** É contemporânea (escrita por Marcos na reunião), tem a afirmação explícita e a recomendação de Rafael; o postmortem de 2022-04-14 confirma o deploy como gatilho. Helena não consta entre os participantes da ata e falou 16 meses depois, de memória; Thiago confirma o efeito (a conta caiu), não o motivo, o que é compatível com a ata. A economia fica registrada como consequência.
2. **Identificação do tenant na API.**
   - Ata 2022-05-20: o middleware identifica a clínica "do usuário logado (ou do token, na API)".
   - Código: `827b1b7` (2022-06-28) criou `IdentificarTenantPorCabecalho`, que lê o header `X-Clinica` (herança do Slack 2021-02-18 15:20), e `routes/api.php` usou `tenant.cabecalho` até `9356b12` (2022-07-12), que passou a usar `['auth:sanctum', 'tenant']`. Durante 2022-06-28 a 2022-07-12 a API identificava o tenant por header, não pelo token. [NEEDS INPUT: se algum cliente do app acessou dados de outra clínica nesse intervalo; nenhuma fonte registra.]
3. **Jobs carregam o tenant.** Ata: "os jobs carregam o `tenant_id` no payload". Código no HEAD: `EnviarLembreteAgendamento` recebe só `agendamentoId` e faz `Agendamento::...->find()` sem definir o `TenantContext`; o escopo global é no-op no worker. Código e ata discordam; o motivo não está registrado.
4. **Início da avaliação.** O e-mail da DPO (2022-05-03) responde a uma consulta sobre "unificar os dados das clínicas" feita em call em 2022-05-02, ou seja, antes da reunião de 2022-05-20 (que a ata apresenta como cumprimento da ação do postmortem). A ideia de unificar já estava em discussão antes da avaliação formal. [NEEDS INPUT: quem propôs e quando; a call de 2022-05-02 não tem registro.]
5. **Cronograma.** A ata fixa 2022-06-10 para a trait/middleware e 2022-06-14 para o comando de cópia; os commits `396964c` (06-07), `e75b0d0` (06-08) e `f60eb60` (06-14) cumprem. A ata previu "ensaio em cópia do banco de produção" (Thiago, 06-17); nenhuma fonte registra o ensaio. O teste de isolamento (`f61f605`) foi em 2022-06-21, depois do prazo de 06-14.
6. `docs/ARQUITETURA.md` ainda descreve o modelo antigo.

## Notas Adicionais
- Data da Decisão pela ata (2022-05-20): reunião de decisão registrada, antes de todos os commits (`396964c`, 2022-06-07).
- Pontuação: base 75 (infraestrutura crítica de domínio) + escopo 25 + custo de mudança 20 + conhecimento 25 = 145.
- A correção de fuso dos lembretes (`81c9949`) nasceu da reescrita feita nesta unificação; é tratada no módulo LEMBRETES (N01).
