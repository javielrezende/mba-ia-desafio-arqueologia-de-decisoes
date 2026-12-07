# ADR-014: Schema único com coluna de tenant e escopo global na aplicação
**Status:** Accepted
**Data:** 2022-05-20
**supersedes:** [ADR-005: Isolamento por clínica com um schema PostgreSQL por clínica](ADR-005-schema-postgres-por-clinica-com-search-path.md)
**depends on:** [ADR-013: Criptografia de campo para CPF e notas clínicas, com hash para busca por CPF](ADR-013-criptografia-de-campo-cpf-notas-clinicas-e-cpf-hash.md)
**relates to:** [ADR-008: Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT](ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md)

## Contexto e Problema

O isolamento entre clínicas era feito com um schema PostgreSQL por clínica. No deploy de 2022-04-12, a migration levou 5h30 em 380 schemas e as clínicas ainda não migradas receberam erro 500 (estado misto). O postmortem gerou a ação de avaliar o modelo de multi-tenancy, e a reunião de 2022-05-20 avaliou quatro opções.

O problema registrado é o tempo de migration, que cresce com o número de clínicas, e o estado misto durante o deploy. Os dados são de saúde e estão sob a LGPD, então o isolamento entre clínicas precisava continuar garantido.

A ata atribui a proposta (d) a Rafael e Marcos, e o e-mail da DPO de 2022-05-03 mostra que Rafael e Helena já a consultavam sobre a unificação em uma call em 2022-05-02 ("a equipe está avaliando"). **Needs Input:** quem levantou a ideia de unificar, e quando, antes de 2022-05-02? A call não tem registro.

## Opções Consideradas

Conforme a ata de 2022-05-20:

1. **(d) Schema único, com identificador da clínica em todas as tabelas e escopo global na aplicação** (escolhida; proposta por Rafael e Marcos).
2. **(a) Manter um schema por clínica, com migrations em paralelo**: reduziria o tempo (cerca de 50 min com 8 processos, no protótipo da Juliana), mas o tempo continua crescendo, o estado misto continua e índices em paralelo podem derrubar o desempenho.
3. **(b) Um banco por clínica** e **(c) schema único com Row Level Security**: ambas descartadas (resumidas abaixo em Decisão).

Em 2019, a coluna de clínica filtrada nas consultas tinha sido descartada pelo risco de vazamento entre clínicas (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3; ver ADR-005). A ata de 2022-05-20 trata esse risco com testes de isolamento e revisão obrigatória de consultas que fogem do escopo global.

## Decisão

Opção escolhida: (d). Todas as tabelas de clínica ganham uma coluna de tenant. Um escopo global na aplicação filtra por ela e a preenche na criação. Um middleware identifica a clínica do usuário autenticado (ou do token, na API) e guarda o tenant da requisição. O comando de migration por clínica deixa de existir e volta a migration única. O escopo não filtra quando não há tenant definido (jobs, comandos e seeders).

O motivo registrado na ata é o deploy: a migration roda uma vez, independentemente do número de clínicas, e não há mais estado misto. A opção (b) foi descartada porque piora a migração e as conexões (limite de conexões do RDS). A opção (c) foi descartada por conflito com o pool de conexões (risco de variável de sessão herdada) e porque ninguém do time domina RLS; Rafael registrou que ela pode ser revisitada. A ata impôs como condição que a unificação só começasse com a criptografia de campos em produção, além de testes de isolamento e revisão obrigatória de consultas que fogem do escopo.

**Needs Input:** além de "ninguém domina RLS" e do pool de conexões, houve medição ou prova de conceito que sustente a rejeição de RLS? Nenhuma está registrada.

## Consequências

### Positivas

- Migration única e deploy sem estado misto (ata 2022-05-20).
- Efeito colateral citado por Thiago na ata: menos conexões e metadados, com possibilidade de instância RDS menor. Em 2023-10-17, Thiago confirma que a conta caiu bastante.

### Negativas

- O isolamento deixou de ser físico e passou a depender de um filtro da aplicação: SQL cru, `DB::table` ou `withoutGlobalScopes` podem trazer dados de outra clínica (riscos listados na ata 2022-05-20).
- A separação física deixa de existir e aumenta o peso dos dados sensíveis em texto claro, o que levou à condição da criptografia de campo (ata 2022-05-20; e-mail da DPO 2022-05-03).
- **Needs Input:** o RIPD foi atualizado? A ata lista a ação "avisar a Paula para atualizar o RIPD", mas nenhuma fonte confirma.

## Divergências entre Fontes

1. **Motivo da unificação.**
   - Ata 2022-05-20: o motivo é o deploy. A economia de RDS "não foi motivo da escolha"; Rafael pediu para não vender a mudança internamente como economia. Foi citada apenas como efeito colateral bem-vindo.
   - Slack #geral 2023-10-17 (Helena): "a unificação do banco foi pra economizar no RDS". Thiago confirma que a conta caiu.
   - **Fonte adotada: a ata (deploy).** Ela é contemporânea à decisão, tem a afirmação explícita e a recomendação de Rafael, e o postmortem de 2022-04-14 confirma o deploy como gatilho. Helena participou da consulta à DPO (2022-05-02 e 2022-05-03), mas não consta entre os participantes da ata e falou 16 meses depois; a ata é adotada pela afirmação explícita de que a economia "não foi motivo da escolha"; a fala de Thiago confirma o efeito (a conta caiu), não o motivo, o que é compatível com a ata. A economia fica registrada como consequência.
2. **Identificação do tenant na API.** A ata prevê tenant "do token, na API". Entre 2022-06-28 (`827b1b7`) e 2022-07-12 (`9356b12`) a API identificou o tenant por cabeçalho; a correção passou a usar o dono do token. Foi adotada a ata, por ser o desenho decidido e o estado vigente no HEAD. **Needs Input:** algum cliente acessou dados de outra clínica nesse intervalo? Nenhuma fonte registra.
3. **Tenant nos jobs.** A ata diz que os jobs carregam o tenant no payload; o código no HEAD não faz isso (o job de lembrete recebe só o identificador do agendamento e roda sem contexto de tenant). Foi adotado o código, por ser o comportamento em vigor; o motivo da diferença não está registrado.
4. **Documento desatualizado.** `docs/ARQUITETURA.md` ainda descreve o schema por clínica, o middleware que ajusta o `search_path` e o comando de migration por clínica; o arquivo não muda desde `dd800dc` (2019-07-03). Foram adotados o código e a ata.

## Evidências

Commits:
- `a3612e0` 2022-04-14 docs: postmortem do deploy de 12/04
- `396964c` 2022-06-07 feat: escopo global de tenant nos models
- `e75b0d0` 2022-06-08 feat: middleware IdentificarTenant
- `08fab1a` 2022-06-09 feat: tabelas da clínica no schema public com tenant_id
- `f60eb60` 2022-06-14 chore: comando para copiar os dados dos schemas
- `f61f605` 2022-06-21 test: isolamento entre clínicas
- `827b1b7` 2022-06-28 refactor: remove schema por clínica
- `9356b12` 2022-07-12 fix(api): tenant identificado pelo dono do token

Arquivos:
- `app/Tenancy/BelongsToTenant.php`
- `app/Tenancy/TenantScope.php`
- `app/Http/Middleware/IdentificarTenant.php`
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`

Rastros:
- `contexto/atas/2022-05-20-reuniao-tenancy.md`
- `docs/postmortems/2022-04-12-deploy-travado.md`
- `contexto/emails/2022-05-03-dpo-criptografia.md`
- `contexto/slack/geral.md`
- `contexto/slack/arquitetura.md`
