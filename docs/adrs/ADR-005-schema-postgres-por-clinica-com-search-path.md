# ADR-005: Isolamento por clínica com um schema PostgreSQL por clínica
**Status:** Superseded
**Data:** 2019-04-02
**superseded by:** [ADR-014: Schema único com coluna de tenant e escopo global na aplicação](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
**depends on:** [ADR-004: PostgreSQL como banco relacional](ADR-004-postgresql-como-banco-relacional.md)

## Contexto e Problema

No kickoff técnico de 2019-04-02, a CEO trouxe a orientação do advogado da empresa: o sistema guardaria dados de saúde, sensíveis pela LGPD, e os dados de cada clínica deveriam ficar isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica a outra. A ata registra só o resumo dessa orientação.

A conta tinha 3 clínicas parceiras na época e chegou a 380 em 2022. Era preciso um modo de separar os dados de cada clínica no PostgreSQL e de a aplicação saber, a cada requisição, de qual clínica se tratava.

O postmortem de 2022-04-12 registra que "em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos, e ninguém percebeu a curva". **Needs Input:** qual era o crescimento esperado de clínicas em 2019? A ata cita apenas 3 clínicas parceiras.

## Opções Consideradas

1. Um schema por clínica no mesmo banco, com as mesmas tabelas em cada um (escolhida).
2. Banco único com uma coluna de identificação da clínica em cada tabela, filtrando por ela nas consultas (descartada no kickoff).

**Needs Input:** outras alternativas, como um banco por clínica, foram avaliadas? A ata de 2019 só registra a opção 2.

## Decisão

Opção escolhida: um schema por clínica (`clinica_<slug>`), com as mesmas tabelas em cada um. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo a cada requisição, por meio de um middleware que ajusta o `search_path`. As tabelas de clínicas e de usuários ficam no schema `public`. As migrations de tabelas de clínica ficaram em pasta separada e um comando migra todos os schemas; outro cria a clínica nova.

A razão registrada na ata é o risco de vazamento: com a coluna de clínica, basta uma consulta sem o filtro para mostrar dados de outra clínica; com schemas separados, uma consulta esquecida não enxerga outra clínica.

## Consequências

### Positivas

- Isolamento físico dos dados entre clínicas: uma consulta esquecida não alcança outra clínica (ata de 2019-04-02).
- **Needs Input:** houve vazamento entre clínicas de 2019 a 2022? Não há registro nas fontes de que o isolamento tenha sido posto à prova.

### Negativas

- O tempo de migration cresceu de forma linear com o número de clínicas: em 2022-04-12 o comando de migração levou cerca de 5h30 para percorrer 380 schemas e clínicas ficaram com erro 500 durante o deploy. O postmortem aponta três fatores na causa raiz: a migration por schema em sequência (efeito direto deste modelo), o código novo publicado antes de todos os schemas migrarem e o release em horário comercial.
- O deploy passou a ter estado misto, com parte dos schemas migrada e parte não.
- A decisão foi substituída em 2022-06-28 (`827b1b7`), quando o código do schema por clínica foi removido, pela [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).

## Divergências entre Fontes

- **Documento desatualizado (não é divergência de motivo).** `docs/ARQUITETURA.md` (atualizado em `dd800dc`, 2019-07-03) descreve o schema por clínica como vigente, enquanto o código foi removido em `827b1b7` (2022-06-28). Adotado o código e o histórico de commits, por refletirem o estado real do sistema; o documento nunca foi atualizado e serve aqui apenas como fonte do motivo (orientação do advogado).
- O Slack de 2021-02-18 diz que o app envia o slug da clínica no login e em um header; a ata de 2019 diz só "pelo usuário logado". Não é conflito de motivo: é extensão para a API. Adotada a ata para a decisão e o Slack como complemento.

## Evidências

- Commits:
  - `3b304c1` 2019-05-06 wip tenancy
  - `7a4da6a` 2019-05-08 schema por clinica: migrations da clinica separadas e search_path no middleware
  - `797ec44` 2019-05-10 comando tenants:migrate
  - `47031f4` 2019-05-17 comando pra criar clinica nova (tenants:criar)
  - `a3612e0` 2022-04-14 docs: postmortem do deploy de 12/04
  - `827b1b7` 2022-06-28 refactor: remove schema por clínica
- Arquivos (removidos do HEAD, existem na história da `main`):
  - `app/Tenancy/GerenciadorSchemas.php`
  - `app/Http/Middleware/DefinirSchemaTenant.php`
  - `app/Console/Commands/TenantsMigrate.php`
- Rastros:
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3, decisão e alternativa descartada)
  - `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas")
  - `docs/postmortems/2022-04-12-deploy-travado.md` (causa raiz e consequências)
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (avaliação que substituiu o modelo)
  - `contexto/slack/arquitetura.md` (2019-05-14, 2021-02-18, 2022-04-12)
