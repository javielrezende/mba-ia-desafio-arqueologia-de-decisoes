# ADR-004: PostgreSQL como banco relacional
**Status:** Accepted
**Data:** 2019-04-02
**relates to:** [ADR-015: Busca de pacientes com Laravel Scout e Meilisearch (prova de conceito rejeitada)](ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md)

## Contexto e Problema

O Horalis usa PostgreSQL desde o primeiro commit: o compose inicial já traz o serviço `postgres:11` e o Dockerfile instala o driver `pdo_pgsql`. A ata do kickoff técnico de 2019-04-02 registra apenas "Banco: Postgres (o Rafael já deixou configurado)", sem motivo nem alternativa.

Em produção, o banco ficou primeiro na mesma VPS da aplicação e, depois da migração para a AWS, passou a ser um Postgres gerenciado (RDS), em uma única instância, segundo o postmortem de 2022-04-12. A versão do serviço no compose de desenvolvimento subiu de 11 para 13, 15 e 16; o banco em si nunca mudou.

O Postgres sustenta outras decisões: o isolamento por schema por clínica (2019), depois substituído pelo schema único com identificador de clínica (2022), Em 2020, o driver de fila em banco foi recusado porque o polling e o lock na tabela `jobs` "pesaria no Postgres, que já fica apertado na VPS de tarde", e pela dúvida de "em qual schema essa tabela ficaria" (Slack 2020-02-12; ver ADR-006).

**Needs Input:** que problema a escolha de um banco relacional resolvia em 2019? A ata só registra a escolha.

## Opções Consideradas

**Needs Input:** quais alternativas foram consideradas? Nenhuma fonte (ata, Slack, commits, ARQUITETURA.md) compara o Postgres com outro banco.

## Decisão

Adotar o PostgreSQL como banco relacional do sistema. A decisão foi registrada na ata do kickoff técnico de 2019-04-02 e já estava refletida na configuração inicial do repositório, de 2019-04-01. As trocas de versão posteriores (13, 15 e 16) são manutenção do ambiente e não alteram a decisão.

**Needs Input:** por que o Postgres foi escolhido? O motivo não está registrado nas fontes.

## Consequências

### Positivas

- Recursos específicos do Postgres, como schemas e `search_path`, sustentaram o isolamento por clínica de 2019 a 2022.
- Um único banco atendeu todos os módulos de dados por mais de sete anos, sem troca de tecnologia.

### Negativas

- **Needs Input:** quais desvantagens ou custos a equipe reconhece nesta escolha? As fontes não as registram; o incidente de 2022-04-12 foi atribuído ao modelo de tenancy, não ao banco.

## Divergências entre Fontes

- **Data da decisão:** o commit `c5c258b` (2019-04-01) já traz o Postgres, um dia antes da ata (2019-04-02). A própria ata explica a ordem ("o Rafael já deixou configurado"), então não há conflito de conteúdo. Foi adotada a ata como data, por ser o registro da decisão; o commit é a primeira materialização dela.
- **Versão e ambiente:** o compose de desenvolvimento usa `postgres:16.15-alpine`, enquanto o postmortem e o Slack falam em RDS sem informar versão, e o repositório não tem infraestrutura como código. Foi adotado o compose para a versão de desenvolvimento; a versão em produção não consta nas fontes.
- **Backup (fora do escopo da decisão):** `docs/ARQUITETURA.md` diz que o backup diário é feito pelo provedor, e a ata de 2019-04-02 diz que o Rafael cuidava dos backups. A fonte adotada e o porquê estão na [ADR-001](ADR-001-hospedagem-em-vps-unica-com-deploy-sh.md), que trata da hospedagem; isso não altera a escolha do banco.

## Evidências

### Commits

- `c5c258b` 2019-04-01 projeto inicial (laravel 5.8)
- `ea99585` 2022-01-18 chore(infra): postgres 13 no compose
- `3962b4f` 2023-04-11 chore(infra): redis 7 e postgres 15
- `c83bd4a` 2024-05-14 chore(infra): postgres 16

### Arquivos

- `docker-compose.yml`
- `config/database.php`
- `docker/Dockerfile`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`: seção 2, "Banco: Postgres (o Rafael já deixou configurado)".
- `docs/ARQUITETURA.md`: "O banco é PostgreSQL."
- `contexto/slack/arquitetura.md`: 2020-02-12, recusa da fila em `database`.
- `docs/postmortems/2022-04-12-deploy-travado.md`: "Postgres gerenciado na AWS (RDS), uma instância".
