# ADR-002: Lembrete de consulta por comando agendado no cron com envio síncrono
**Status:** Superseded
**Data:** 2019-04-02
**superseded by:** [ADR-006: Fila Redis com worker dedicado e um job por lembrete](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e Problema

O MVP previa que o paciente recebesse por e-mail um lembrete do atendimento (ata do kickoff, 2019-04-02, seção 1). Era preciso entregar isso com o mínimo de infraestrutura. A ata registra apenas "Lembretes: comando agendado no cron (detalhes com a Juliana)".

O lembrete nasceu como um comando agendado a cada 10 minutos no agendador da aplicação, acionado pelo cron do servidor a cada minuto. O comando percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora (uma conexão SMTP por mensagem) e marca o agendamento como lembrado. Não havia fila nem trava contra execuções sobrepostas. O caráter síncrono aparece só no Slack de 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas".

## Opções Consideradas

1. Comando agendado no cron com envio síncrono dentro do laço (escolhida).
2. Manter o comando e apenas impedir execuções sobrepostas. Foi proposta em 2020-02-11 como paliativo e rejeitada como solução única ("resolve a duplicação, não o tempo"). É posterior à decisão original.

**Needs Input:** quais alternativas foram consideradas em 2019 para o disparo do lembrete (por exemplo fila desde o início)? As fontes não registram nenhuma.

## Decisão

Enviar o lembrete por um comando agendado no cron, de forma síncrona, sem fila e sem controle de sobreposição. A fonte dá como razão a escala da época: eram 3 clínicas e a execução levava cerca de 20 segundos.

**Needs Input:** por que cron com comando em vez de fila já em 2019? A ata remete a uma conversa com a Juliana sem registro.

## Consequências

### Positivas

- Solução simples, sem infraestrutura adicional (sem Redis e sem worker), compatível com a hospedagem em VPS única.
- Baixa complexidade: um comando e uma mensagem de e-mail.

### Negativas

- O tempo de execução cresce com o número de clínicas e o SMTP lento atrasa o comando inteiro.
- Em 2020-02-10 o comando levou 14 minutos, a execução seguinte começou antes do fim da anterior e pacientes receberam o lembrete duas ou três vezes (Slack, 2020-02-11).
- A decisão durou 8 meses e foi substituída em 2020-02-17.

## Divergências entre Fontes

- Datas da decisão: a ata (2019-04-02) cobre apenas o cron; o "síncrono" vem do Slack de 2019-06-03. Adotada a data da ata, 2019-04-02, por ser o primeiro registro da decisão e a data da `Data da Decisão` do potential ADR.
- `docs/ARQUITETURA.md` ainda descreve o envio síncrono e não menciona fila, enquanto o código posterior usa fila. Adotado o histórico de commits e o Slack, por serem posteriores; o documento não foi atualizado depois de 2019-07.

## Evidências

Commits:
- `2187466` 2019-06-04 lembrete de consulta por email
- `48fa4b5` 2019-06-25 script de deploy na vps
- `d79772d` 2020-02-17 lembretes:enviar vira lembretes:enfileirar

Arquivos:
- `app/Console/Commands/EnviarLembretes.php` (removido do HEAD; existe na história da main)
- `app/Console/Kernel.php`
- `scripts/crontab`

Rastros:
- `contexto/atas/2019-04-02-kickoff-tecnico.md`
- `contexto/slack/arquitetura.md`
- `docs/ARQUITETURA.md`
