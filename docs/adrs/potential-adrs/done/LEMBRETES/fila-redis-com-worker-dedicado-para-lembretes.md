# ADR Potencial: Fila Redis com worker dedicado e um job por lembrete (e primeira entrada do Redis no sistema)

**Módulo**: LEMBRETES
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 125)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2020-02-12 (fonte: `contexto/slack/arquitetura.md`, 2020-02-12 10:25, "fechado: redis + worker dedicado")
**Situação no HEAD**: Vigente, emendada em 2024-03-12 por `83763e2` (timeout, tries e backoff; ver N02 abaixo)
**Janela da decisão**: 2020-02-11 09:33 (decisão de tirar o envio do comando e de usar `withoutOverlapping`) até 2020-02-27 (`8142e75`, último commit da implementação original)

---

## Contexto de ADRs Existentes

ℹ️ **DECISÕES RELACIONADAS**

- Substitui `consider/LEMBRETES/lembrete-sincrono-por-comando-no-cron.md` (D08).
- Redis é infraestrutura (Step 0, categoria 1) e esta é a sua introdução no sistema. Não existe potential ADR de Redis em `CROSS` (conferido em `potential-adrs/*/CROSS/` e `done/`); por orientação do coordenador a decisão fica neste módulo, com o aspecto Redis marcado aqui. Se for criado um ADR de Redis em `CROSS` (por exemplo para sessão e cache, D18), este deve ser citado como origem.
- Depende de `must-document/CROSS/hospedagem-em-vps-unica-com-deploy-sh.md` (Redis nasceu como contêiner na VPS) e é mantida por `must-document/CROSS/migracao-da-vps-para-aws.md` (ElastiCache).

---

## O Que Foi Identificado

Em 2020-02-11 a Clínica Movimento reclamou de lembretes duplicados: o comando síncrono `lembretes:enviar` levou 14 minutos e, rodando a cada 10, duas execuções pegaram os mesmos agendamentos. No dia seguinte (2020-02-12) o time discutiu o driver de fila (`database`, `redis` ou `sqs`) e Rafael fechou: "redis + worker dedicado", com o comando virando `lembretes:enfileirar`, que só seleciona o que vence e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` ("separa da default pq vai ter outras coisas lá"). Juliana pediu uma trava contra despacho duplicado e Marcos propôs um lock no cache por agendamento. O `withoutOverlapping` no agendamento já tinha sido aceito na véspera.

Implementação: `e4cf1d5` (2020-02-12, contêineres `redis` e `worker` no compose e `horalis-worker.conf` do supervisor na VPS), `2fb26b9` (2020-02-13, o job), `d79772d` (2020-02-17, o comando passa a enfileirar; deploy em produção nessa data, Slack 2020-02-17 09:40), `6252025` (2020-02-19, tabela de `failed_jobs`) e `8142e75` (2020-02-27, a trava `Cache::add("lembretes:enfileirado:...")` por agendamento, com TTL de 1 hora). Hoje o `docker-compose.yml` tem o serviço `worker` (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`), `QUEUE_CONNECTION=redis` e `redis:7.2.16-alpine`.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: todo o envio de notificações passa por aqui; o Redis introduzido para isso virou depois fila, sessão e cache (D18, `4e96d46`, 2021-08-17).
- **Trade-offs**: um serviço novo para operar (Redis) e um processo a mais (worker), contra envio assíncrono, tempo do comando de 20 s para 3 s (Slack 2020-02-17: "o enfileirar tá rodando em 3 segundos") e retentativa por job. Jobs perdidos se o Redis cair sem persistência: [NEEDS INPUT: a persistência do Redis não está documentada; o postmortem diz só que os jobs "ficaram no Redis e puderam ser reprocessados"].
- **Complexidade**: média (comando produtor, job, worker, supervisor ou contêiner, lock de cache).
- **Conhecimento do Time**: todo mundo que mexe em notificação precisa saber das duas camadas de idempotência (lock de cache no despacho e `lembrete_enviado_em` no job) e da fila `notificacoes`.
- **Implicações Futuras**: o worker é ponto de falha em deploy (postmortem 2022-04-12: jobs falharam durante deploy travado, ~1.900 atrasados e ~300 perdidos).
- **Contexto Temporal**: estável desde 2020-02, ~6,8 anos. Score: Step 0 categoria 1 (Redis, base 75) + escopo 20 + custo de mudança 15 + conhecimento 15 = 125 (a parte "qual fila" sozinha, sem o Redis como infraestrutura, ficaria na faixa de 70 a 80).

## Evidências no Codebase

### Arquivos-Chave
- [`app/Console/Commands/EnfileirarLembretes.php`](../../../../../app/Console/Commands/EnfileirarLembretes.php) - produtor, lock `Cache::add` por agendamento
- [`app/Jobs/EnviarLembreteAgendamento.php`](../../../../../app/Jobs/EnviarLembreteAgendamento.php) - job, `onQueue('notificacoes')`, `$tries`, `$timeout`, `$backoff`
- [`app/Console/Kernel.php`](../../../../../app/Console/Kernel.php) - linha 15: `everyTenMinutes()->withoutOverlapping()`
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviços `worker` e `redis`
- [`config/queue.php`](../../../../../config/queue.php) - conexão `redis`, `retry_after` 90 (valor do skeleton Laravel, `c5c258b`, não ajustado por decisão do time)
- [`scripts/supervisor/horalis-worker.conf`](../../../../../scripts/supervisor/horalis-worker.conf) - worker na VPS (`e4cf1d5`), removido junto com o deploy da VPS em `cad4e26`; caminho como estava no commit
- [`tests/Feature/Lembretes/EnfileirarLembretesTest.php`](../../../../../tests/Feature/Lembretes/EnfileirarLembretesTest.php)

### Evidência de Código
```php
// app/Console/Commands/EnfileirarLembretes.php
if (Cache::add("lembretes:enfileirado:{$id}", true, now()->addHour())) {
    EnviarLembreteAgendamento::dispatch($id);
    $total++;
}
```
```yaml
# docker-compose.yml
worker:
  command: php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60
```

### Análise de Impacto
- Introduzido: `e4cf1d5` (2020-02-12, Redis e worker), `2fb26b9` (2020-02-13, job), `d79772d` (2020-02-17, enfileirar)
- Modificado: `6252025` (2020-02-19, failed jobs), `8142e75` (2020-02-27, lock de cache); `827b1b7` (2022-06-28, o job deixa de receber `tenant_id` e o lock deixa de usar o tenant, ao unificar os schemas, D06); `81c9949` (2022-11-08, "agora" no fuso da clínica, ver N01); `83763e2` (2024-03-12, N02)
- Substituído: o worker em supervisor da VPS pelo contêiner `worker` em `cad4e26` (2021-06-08) e `d93c79b` (2021-06-15); o Redis de contêiner na VPS pelo ElastiCache em 2021-06 (Slack 2021-06-07, sem commit de infra)
- Afeta: LEMBRETES, CROSS (compose, deploy), TENANT (job carregava `tenant_id` até `827b1b7`), AGENDA (`lembrete_enviado_em`)
- Temas: "lembrete duplicado", "worker dedicado", "lock", "failed jobs"

### Alternativas (se observável)
Registradas em `contexto/slack/arquitetura.md` 2020-02-12 10:10 a 10:19:
- Driver `database`: "o mais fácil, só a tabela jobs" (Marcos). Rejeitado por Rafael: polling e lock na tabela pesariam no Postgres, "que já fica apertado na VPS de tarde", e a dúvida de em qual schema a tabela `jobs` ficaria (era a época do schema por clínica).
- SQS: "seria legal mas a gente nem tá na aws" (Juliana). Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".
- `withoutOverlapping` sozinho (Slack 2020-02-11 09:30): resolve duplicação, não o tempo; entrou junto com a fila.

### Emenda N02: timeout, tries e backoff (`83763e2`, 2024-03-12)
Decidido em consolidar aqui, sem ADR próprio (ver `candidatos-descartados.md`, N02). Em 2024-03-11 o Twilio ficou instável e jobs ficaram presos e repetidos: o job tinha `$timeout=120` e 5 tentativas, o worker o timeout padrão de 60 s, então o worker matava o job, que voltava para a fila e às vezes o SMS já tinha saído (Thiago, Slack 2024-03-12 09:52). Ajuste: `$timeout=30`, `$tries=3`, `$backoff=[30,120,300]` no job e `--tries=3 --timeout=60` no worker; `retry_after` do Redis (90) deve ser maior que o timeout do worker.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Duplicidade e demora do envio síncrono (Slack 2020-02-11).
- Por que esta abordagem foi escolhida? Redis: leve (Juliana), sem pesar o Postgres (Rafael), sem depender da AWS (Rafael), Laravel "já tem tudo pronto" (Marcos).
- Que alternativas foram consideradas? `database` e SQS (acima). [NEEDS INPUT: nenhuma outra (RabbitMQ, Beanstalkd) aparece nos rastros.]
- A revisão de SQS prometida por Rafael ("se um dia a gente for pra lá a gente revê") aconteceu na migração para a AWS em 2021? [NEEDS INPUT: o Slack 2021-06-07 só diz "RDS, ElastiCache, aplicação e worker"; não há registro de reavaliação.]
- Quais são as consequências de longo prazo? Redis virou dependência de fila, sessão e cache; o worker precisa ser pausado em deploys com migration (ação do postmortem 2022-04-12, prazo 2022-04-29). [NEEDS INPUT: se essa ação foi concluída]. [NEEDS INPUT: persistência e política de reprocessamento do Redis.]

## Rastros

- `contexto/slack/arquitetura.md` 2020-02-11 09:14 a 09:36: gatilho, "então vamos tirar o envio de dentro do comando, e o withoutOverlapping entra junto".
- `contexto/slack/arquitetura.md` 2020-02-12 10:10 a 10:29: comparação de drivers, "fechado: redis + worker dedicado", fila `notificacoes`, lock no cache por agendamento.
- `contexto/slack/arquitetura.md` 2020-02-14 e 2020-02-17: deploy da fila (não na sexta), "fila no ar", worker com supervisor.
- `contexto/slack/arquitetura.md` 2024-03-12 09:50 a 10:01, 2024-03-13 11:20: N02.
- `docs/postmortems/2022-04-12-deploy-travado.md`: worker em contêiner, "Redis gerenciado (ElastiCache) para fila e sessões", jobs reprocessados com `queue:retry`, lembretes atrasados.
- `docs/ARQUITETURA.md`: não menciona fila nem Redis (escrito antes, 2019).

## Divergências entre Fontes

- Slack 2020-02-12 10:28 a 10:29 decide o lock de cache no dia 12; o commit do lock é `8142e75` de 2020-02-27, dez dias depois do deploy da fila (2020-02-17). Entre 17 e 27 a fila rodou só com `withoutOverlapping` e `lembrete_enviado_em`. [NEEDS INPUT: se houve duplicidade nesse intervalo; Slack 2020-02-18 diz "nenhuma reclamação de duplicado desde ontem".]
- A chave do lock mudou: com tenants por schema incluía o `tenant_id` (`8142e75`); no HEAD só o id do agendamento (`827b1b7`), porque o schema único tornou o id global.
- O comando original comparava `now()` do Postgres; o HEAD usa `$tenant->agora()` (N01).
- `docs/ARQUITETURA.md` ainda descreve o envio síncrono (ver D08); o código e o Slack divergem dele desde 2020-02-17.
- A primeira configuração do worker usava `--tries=5` (`e4cf1d5`) e o job `tries=5`/`timeout=120`; o HEAD usa 3/30 (N02).

## ADRs Potenciais Relacionados

- **supersedes** `consider/LEMBRETES/lembrete-sincrono-por-comando-no-cron.md` (`d79772d`; Slack 2020-02-11 e 2020-02-12)
- **depends on** `must-document/CROSS/hospedagem-em-vps-unica-com-deploy-sh.md` (Redis e worker na VPS, `e4cf1d5`) e **relates to** `must-document/CROSS/migracao-da-vps-para-aws.md` (ElastiCache, Slack 2021-06-07)
- **relates to** `must-document/TENANT/schema-unico-com-tenant-id-e-escopo-global.md` (o job perdeu o `tenant_id` em `827b1b7`; a rejeição do driver `database` citava o schema por clínica)
- **relates to** `must-document/TENANT/schema-postgres-por-clinica-com-search-path.md` (o job carregava o tenant e trocava o `search_path`)
- **relates to** (futuro) uma decisão de sessão e cache em Redis (D18, `4e96d46`), que depende do Redis introduzido aqui
- É base de `must-document/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md` e `must-document/LEMBRETES/whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md` (ambas usam este job)

## Notas Adicionais

- N01 (`81c9949`): o bug do fuso nasceu em `827b1b7` e não afeta esta decisão; vai em `candidatos-descartados.md`.
- Dúvida de classificação para o coordenador: "Redis como infraestrutura" poderia ser uma decisão de CROSS (categoria 1) e "fila assíncrona de lembretes" uma de LEMBRETES. Mantida em um só arquivo por orientação ("uma decisão por ADR" mantida: a escolha do Redis foi tomada para a fila).
