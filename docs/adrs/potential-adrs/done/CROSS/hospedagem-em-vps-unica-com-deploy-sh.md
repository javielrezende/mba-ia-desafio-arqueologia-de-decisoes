# ADR Potencial: Hospedagem em uma VPS única, com deploy por scripts/deploy.sh (substituída)

**Módulo**: CROSS
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 125)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2019-04-02 (fonte: contexto/atas/2019-04-02-kickoff-tecnico.md)
**Janela da decisão**: 2019-04-02 (ata) até 2021-06-08 (`cad4e26`, remoção do script de deploy). Primeiro commit que implementa: `48fa4b5` (2019-06-25).
**Situação no HEAD**: Substituída por [Migração da VPS para AWS](./migracao-da-vps-para-aws.md). Removida em `cad4e26` (2021-06-08).
**Categoria Step 0**: 1 (infraestrutura de hospedagem)

---

## O Que Foi Identificado

Na ata do kickoff (2019-04-02) a hospedagem ficou definida como "uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups". `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14) descreve a produção como "uma única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor". O deploy era o script `scripts/deploy.sh` (`48fa4b5`, 2019-06-25): `ssh` na VPS, `php artisan down`, `git pull`, `composer install`, `migrate`, `tenants:migrate`, caches e `systemctl reload php-fpm`, acompanhado de `scripts/crontab` com o `schedule:run` a cada minuto.

A VPS evoluiu com a fila: `e4cf1d5` (2020-02-12) acrescentou `queue:restart` ao deploy e `scripts/supervisor/horalis-worker.conf` (worker sob supervisor na VPS). Em 2020-05-06 o disco chegou a 85% e Rafael limpou dumps antigos de backup (Slack). A decisão foi encerrada quando a infraestrutura migrou para a AWS: `cad4e26` (2021-06-08, "remove script de deploy da vps") apagou `deploy.sh`, `crontab` e o arquivo do supervisor.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: definiu onde e como o sistema rodava e era implantado durante quase dois anos (de 2019-06 a 2021-06) e condicionou a fila (Slack 2020-02-12: Redis "na VPS", sem SQS porque "a gente nem tá na aws").
- **Trade-offs**: custo e simplicidade de um servidor único contra risco de ponto único de falha e disco compartilhado (Postgres "apertado na VPS de tarde", Slack 2020-02-12 10:15).
- **Complexidade**: baixa.
- **Conhecimento do Time**: histórico; quem herda o sistema precisa saber que já houve outro modelo para ler commits e docs antigos.
- **Implicações Futuras**: a decisão foi substituída; o ADR registra o ciclo de vida (Superseded).
- **Contexto Temporal**: vigente por cerca de 26 meses (2019-04 a 2021-06).

## Evidências no Codebase

### Arquivos-Chave (todos removidos; caminhos como estavam nos commits citados)
- `scripts/deploy.sh` - `48fa4b5` (2019-06-25); alterado em `5f57d55`, `e4cf1d5`, `2069974`; removido em `cad4e26`
- `scripts/crontab` - `48fa4b5`; removido em `cad4e26`
- `scripts/supervisor/horalis-worker.conf` - `e4cf1d5` (2020-02-12); removido em `cad4e26`
- [`docs/ARQUITETURA.md`](../../../../../docs/ARQUITETURA.md) - seção "Infraestrutura" (desatualizada)

### Evidência de Código
```bash
# scripts/deploy.sh (48fa4b5)
SERVIDOR=${SERVIDOR:-deploy@vps1.horalis.example}
ssh "$SERVIDOR" bash -s <<EOF
php artisan down; git pull; composer install --no-dev ...
php artisan migrate --force
php artisan tenants:migrate
```

### Análise de Impacto
- Introduzido: 2019-06-25 (`48fa4b5`); decisão em 2019-04-02 (ata)
- Modificado: `5f57d55` (2019-12-10, php7.4-fpm), `e4cf1d5` (2020-02-12, `queue:restart` e supervisor), `2069974` (2021-01-12, php8.0)
- Substituído: `cad4e26` (2021-06-08)
- Afeta: infraestrutura e processo de deploy (4 arquivos em `scripts/`)
- Temas: "deploy", "vps", "worker"

### Alternativas (observável)
Nenhuma registrada. A ata só cita "uma VPS contratada pelo Rafael".

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Colocar o MVP no ar em três meses (ata 2019-04-02, seção 1).
- Por que esta abordagem foi escolhida? [NEEDS INPUT: a ata não dá motivo para a VPS, só o fato.]
- Que alternativas foram consideradas? [NEEDS INPUT: nenhuma registrada (outros provedores, PaaS, nuvem).]
- Quais são as consequências de longo prazo? A saída da VPS é registrada em outra decisão (migração para AWS). [NEEDS INPUT: o gatilho da saída da VPS não está registrado.]

## ADRs Potenciais Relacionados
- superseded by: [Migração da VPS para AWS](./migracao-da-vps-para-aws.md). Evidência: `cad4e26` (2021-06-08); Slack #arquitetura 2021-06-07 09:35.
- relates to: [PostgreSQL como banco relacional](./postgresql-como-banco-relacional.md) (mesma VPS).
- relates to: Fila Redis com worker dedicado (módulo LEMBRETES, ainda não analisado). Evidência: `e4cf1d5` (2020-02-12); Slack 2020-02-12 10:21 ("sobe um container de redis na VPS").

## Rastros
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups."
- `docs/ARQUITETURA.md`, "Infraestrutura": "Produção roda numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor." e "O deploy é feito com `scripts/deploy.sh`."
- `contexto/slack/arquitetura.md`, 2020-02-12 10:15 e 10:19 (Postgres apertado na VPS; "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê"); 2020-05-06 14:20 a 2020-05-11 09:10 (disco a 85%, limpeza de dumps).
- `contexto/slack/arquitetura.md`, 2021-06-07 09:35: "a VPS desliga dia 30".

## Divergências entre Fontes
- Backups: a ata diz que Rafael cuida "do servidor e dos backups" e o Slack 2020-05-06 confirma ("eu. tem dump velho lá"); `docs/ARQUITETURA.md` diz "backup diário do banco feito pelo provedor".
- Worker: Slack 2020-02-17 09:40 diz "worker rodando no container `worker`, com supervisor reiniciando se cair" e Slack 2020-02-12 10:21 fala em "container de redis na VPS"; o commit `e4cf1d5` configura o worker via supervisor chamando `php /var/www/horalis/artisan` diretamente na VPS, e o Dockerfile e o compose são só de desenvolvimento. [NEEDS INPUT: se produção na VPS usava contêineres ou processos nativos.]
- A VPS "desliga dia 30" (Slack 2021-06-07), mas `cad4e26` removeu o script de deploy em 2021-06-08, antes do desligamento.
- `docs/ARQUITETURA.md` continua descrevendo a VPS e `deploy.sh` como atuais, embora ambos tenham saído do repositório em 2021.

## Notas Adicionais
Primeiro commit que implementa (2019-06-25) vem depois da ata (2019-04-02) e de `docs/ARQUITETURA.md` (2019-06-14).
