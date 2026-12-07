# ADR-006: Fila Redis com worker dedicado e um job por lembrete
**Status:** Accepted
**Data:** 2020-02-12
**supersedes:** [ADR-002: Lembrete de consulta por comando agendado no cron com envio síncrono](ADR-002-lembrete-sincrono-por-comando-no-cron.md)

## Contexto e Problema

Em 2020-02-11 a Clínica Movimento reclamou de lembretes duplicados. O comando síncrono de envio levou 14 minutos e, como rodava a cada 10, duas execuções pegaram os mesmos agendamentos. O time decidiu tirar o envio de dentro do comando e manter o `withoutOverlapping` no agendamento.

No dia seguinte (2020-02-12) o time discutiu o driver de fila (`database`, `redis` ou `sqs`) e fechou "redis + worker dedicado". O comando passou a só selecionar o que vence e despachar um job por lembrete, na fila `notificacoes`, separada da `default` porque "vai ter outras coisas lá". Foi também a primeira entrada do Redis no sistema. Juliana pediu uma trava contra despacho duplicado, e Marcos propôs um lock no cache por agendamento.

Em 2024-03-11 o Twilio ficou instável e jobs ficaram presos e repetidos. O job tinha timeout de 120 s e 5 tentativas, e o worker usava o timeout padrão de 60 s. O worker matava o job, que voltava para a fila, e às vezes o SMS já tinha saído. O ajuste de timeout, tentativas e backoff (`83763e2`) foi consolidado nesta decisão como evolução, sem ADR própria.

## Opções Consideradas

1. **Fila Redis com worker dedicado e um job por lembrete** (escolhida).
2. **Driver `database`**: "o mais fácil, só a tabela jobs" (Marcos). Rafael rejeitou porque polling e lock na tabela pesariam no Postgres, "que já fica apertado na VPS de tarde". Havia ainda a dúvida de em qual schema ficaria a tabela de jobs, na época do schema por clínica.
3. **SQS**: "seria legal mas a gente nem tá na aws" (Juliana). Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

O `withoutOverlapping` sozinho (Slack 2020-02-11) resolvia a duplicação, mas não o tempo de execução. Por isso entrou junto com a fila. **Needs Input:** as fontes não mostram outras alternativas, como RabbitMQ ou Beanstalkd; elas foram avaliadas?

## Decisão

Opção escolhida: fila Redis com worker dedicado. O comando de agendamento passou a enfileirar (`d79772d`) e cada lembrete virou um job na fila `notificacoes`. Os motivos registrados no Slack de 2020-02-12 são: Redis é leve (Juliana), não pesa o Postgres (Rafael), não exige conta na AWS (Rafael) e o Laravel "já tem tudo pronto" (Marcos).

A idempotência ficou em duas camadas: um lock de cache por agendamento no despacho, com validade de 1 hora (`8142e75`), e o registro de envio do lembrete dentro do job. Após o ajuste de 2024, o job tem timeout de 30 s, 3 tentativas e backoff crescente (30, 120 e 300 s). O worker roda com 3 tentativas e timeout de 60 s. O valor de `retry_after` do Redis (90) é o do skeleton do Laravel e deve ser maior que o timeout do worker.

O worker nasceu como processo do supervisor na VPS (`e4cf1d5`) e passou a contêiner `worker` em 2021-06 (`cad4e26`). O Redis passou de contêiner na VPS para ElastiCache em 2021-06 (Slack 2021-06-07).

## Consequências

### Positivas

- O comando, que em 2020-02-10 levou 14 minutos (Slack 2020-02-11), passou a rodar em 3 segundos (Slack 2020-02-17: "o enfileirar tá rodando em 3 segundos"), e o envio ficou assíncrono, com retentativa por job.
- Cessaram as reclamações de duplicidade: Slack 2020-02-18, "nenhuma reclamação de duplicado desde ontem".
- Jobs com falha ficam registrados (tabela de failed jobs, `6252025`) e podem ser reprocessados. No postmortem de 2022-04-12 eles "ficaram no Redis e puderam ser reprocessados".

### Negativas

- Um serviço novo para operar (Redis) e um processo a mais (worker).
- O worker é ponto de falha em deploy. No postmortem de 2022-04-12, jobs falharam durante um deploy travado e cerca de 1.900 lembretes atrasaram e cerca de 300 se perderam.
- **Needs Input:** a persistência e a política de reprocessamento do Redis não estão documentadas; jobs se perdem se o Redis cair sem persistência?
- O Redis virou dependência de fila, sessão e cache (`4e96d46`, 2021-08-17). Quem mexe em notificação precisa conhecer as duas camadas de idempotência e a fila `notificacoes`.
- **Needs Input:** a ação do postmortem de 2022-04-12 de pausar o worker em deploys com migration (prazo 2022-04-29) foi concluída?

## Divergências entre Fontes

- **Lock de cache.** O Slack de 2020-02-12 (10:28 a 10:29) decide o lock no mesmo dia, mas o commit do lock (`8142e75`) é de 2020-02-27, dez dias depois do deploy da fila (2020-02-17). Adotamos o commit como data de entrada em vigor do lock e o Slack como data da decisão. Entre 17 e 27 a fila rodou só com `withoutOverlapping` e o registro de envio no job.
- **Chave do lock.** Com tenants por schema ela incluía o `tenant_id` (`8142e75`). No HEAD usa só o id do agendamento (`827b1b7`), porque o schema único tornou o id global. Adotamos o HEAD, por ser o código em vigor.
- **Tentativas e timeout.** A configuração original usava 5 tentativas no worker e no job, com timeout de 120 s no job (`e4cf1d5`). O HEAD usa 3 tentativas e 30 s (`83763e2`). Adotamos o HEAD, pelo ajuste de 2024.
- **Descrição do envio.** `docs/ARQUITETURA.md` ainda descreve o envio síncrono e não menciona fila nem Redis. Adotamos o código e o Slack, que o contradizem desde 2020-02-17. O documento é anterior à decisão.

## Evidências

Commits:
- `e4cf1d5` 2020-02-12 redis e worker no docker-compose
- `2fb26b9` 2020-02-13 job de envio do lembrete
- `d79772d` 2020-02-17 lembretes:enviar vira lembretes:enfileirar
- `6252025` 2020-02-19 tabela de failed jobs
- `8142e75` 2020-02-27 evita lembrete duplicado na fila
- `cad4e26` 2021-06-08 chore: remove script de deploy da vps
- `827b1b7` 2022-06-28 refactor: remove schema por clínica
- `83763e2` 2024-03-12 chore: ajusta timeout, tries e backoff dos jobs

Arquivos:
- `app/Console/Commands/EnfileirarLembretes.php`
- `app/Jobs/EnviarLembreteAgendamento.php`
- `docker-compose.yml`
- `config/queue.php`
- `scripts/supervisor/horalis-worker.conf` (removido no commit `cad4e26`)

Rastros:
- `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-02-17, 2020-02-18, 2021-06-07, 2024-03-12)
- `docs/postmortems/2022-04-12-deploy-travado.md`
- `docs/ARQUITETURA.md`
