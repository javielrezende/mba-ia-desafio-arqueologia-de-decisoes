# ADR-001: Hospedagem em uma VPS única, com deploy por script
**Status:** Superseded
**Data:** 2019-04-02
**superseded by:** [ADR-010: Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner)](ADR-010-migracao-da-vps-para-aws.md)

## Contexto e Problema

O MVP precisava entrar no ar em três meses (ata do kickoff técnico, 2019-04-02). A ata definiu a hospedagem como "uma VPS contratada pelo Rafael", com ele cuidando do servidor e dos backups.

A arquitetura documentada em 2019-06 (`fd9a487`) descreve a produção como um único servidor que concentra servidor web, PHP-FPM, PostgreSQL e o agendador (cron). O deploy era feito por `scripts/deploy.sh`, versionado em `48fa4b5` (2019-06-25) e citado no documento a partir de `dd800dc` (2019-07-03). O script acessava a VPS por `ssh`, colocava a aplicação em manutenção, atualizava o código e as dependências, rodava as migrações (central e por tenant), refazia os caches e recarregava o PHP-FPM. Um arquivo de crontab acompanhava o script para disparar o agendador a cada minuto.

A VPS evoluiu com a fila: em 2020-02-12 o deploy passou a reiniciar a fila e um worker supervisionado foi adicionado à própria VPS. Nessa discussão, Redis ficou "na VPS" e SQS foi descartada porque "a gente nem tá na aws".

## Opções Consideradas

**Needs Input:** quais alternativas foram consideradas? A ata só cita a VPS contratada pelo Rafael; outros provedores, PaaS ou nuvem não aparecem nas fontes.

## Decisão

Hospedar toda a produção em uma única VPS e implantar por script de deploy versionado no repositório.

**Needs Input:** por que a VPS foi escolhida? A ata registra apenas o fato, sem motivo.

O script de deploy é a forma de implantar nessa VPS, não uma decisão à parte: entrou no repositório em `48fa4b5` (2019-06-25) sem discussão registrada. **Needs Input:** por que deploy por script via `ssh` e não outro mecanismo? As fontes não dizem.

## Consequências

### Positivas

- O MVP entrou no ar para as três clínicas parceiras dentro do prazo, nessa hospedagem (Slack #arquitetura, 2019-07-01: "MVP no ar pras três parceiras").
- **Needs Input:** que vantagens o time viu em uma VPS própria (custo, controle, familiaridade)? A ata registra o fato e o responsável (Rafael), não os benefícios esperados.

### Negativas

- Banco, aplicação e agendador compartilham o mesmo disco e a mesma máquina: o Postgres ficou "apertado na VPS" (Slack, 2020-02-12) e o disco chegou a 85% em 2020-05-06, exigindo limpeza manual de dumps antigos.
- Na escolha da fila (2020-02-12), o SQS foi descartado porque a empresa não estava na AWS ("não vou abrir conta na aws só pra ter fila"); a fila ficou em Redis na própria VPS (ver [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- A decisão foi encerrada com a migração da infraestrutura para a AWS: o script de deploy, o crontab e a configuração do supervisor foram removidos em 2021-06-08, com desligamento da VPS previsto para o dia 30 (Slack #arquitetura, 2021-06-07). A decisão que a substitui é a migração da VPS para a AWS.
- A seção "Infraestrutura" de `docs/ARQUITETURA.md` continua descrevendo a VPS e o script de deploy como atuais, embora tenham saído do repositório.

**Needs Input:** qual foi o gatilho da saída da VPS? As fontes registram a data do desligamento, não o motivo.

## Divergências entre Fontes

- **Backups.** A ata diz que Rafael cuida "do servidor e dos backups", e o Slack de 2020-05-06 confirma (dumps antigos no servidor). `docs/ARQUITETURA.md` diz "backup diário do banco feito pelo provedor". Adotada a ata, por ser anterior ao documento (2019-04-02 contra 2019-06-14), e corroborada pelo Slack de 2020-05-06 (dumps guardados pelo Rafael no servidor); a descrição de `docs/ARQUITETURA.md` não é confirmada por outra fonte. As duas versões podem ser complementares (backup do provedor e dumps próprios). **Needs Input:** o provedor também fazia backup diário?
- **Worker em produção.** O Slack de 2020-02-12 e 2020-02-17 fala em "container de redis na VPS" e em worker "no container `worker`", mas o commit `e4cf1d5` configura o worker sob supervisor chamando a aplicação diretamente na VPS, e o Dockerfile e o compose são só de desenvolvimento. Adotado o commit, por ser o artefato efetivamente implantado. **Needs Input:** a produção na VPS usava contêineres ou processos nativos?
- **Data do fim.** O Slack de 2021-06-07 diz que a VPS "desliga dia 30", mas o script de deploy foi removido em 2021-06-08, antes do desligamento. Adotado o commit para a data de remoção do script; o desligamento fica registrado como informado no Slack.

## Evidências

### Commits

- `fd9a487` 2019-06-14 documentação da arquitetura
- `48fa4b5` 2019-06-25 script de deploy na vps
- `dd800dc` 2019-07-03 atualiza doc de arquitetura
- `e4cf1d5` 2020-02-12 redis e worker no docker-compose
- `cad4e26` 2021-06-08 chore: remove script de deploy da vps

### Arquivos

- `scripts/deploy.sh` (removido em `cad4e26`)
- `scripts/crontab` (removido em `cad4e26`)
- `scripts/supervisor/horalis-worker.conf` (removido em `cad4e26`)
- `docs/ARQUITETURA.md`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`
- `contexto/slack/arquitetura.md`
- `docs/ARQUITETURA.md`
