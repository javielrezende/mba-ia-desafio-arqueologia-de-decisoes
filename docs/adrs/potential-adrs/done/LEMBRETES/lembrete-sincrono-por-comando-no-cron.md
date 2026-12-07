# ADR Potencial: Lembrete de consulta por comando agendado no cron, com envio síncrono

**Módulo**: LEMBRETES
**Categoria**: Arquitetura
**Prioridade**: Considerar (Score: 95)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2019-04-02 (fonte: `contexto/atas/2019-04-02-kickoff-tecnico.md`)
**Situação no HEAD**: Substituída por "Fila Redis com worker dedicado" (`d79772d`, 2020-02-17)
**Janela da decisão**: 2019-04-02 (ata: "Lembretes: comando agendado no cron") até 2019-06-04 (`2187466`, primeiro commit que implementa). O "síncrono" aparece só depois, em `contexto/slack/arquitetura.md` 2019-06-03 15:42.

---

## Contexto de ADRs Existentes

ℹ️ **DECISÕES RELACIONADAS**

- Hospedagem em VPS única (`potential-adrs/must-document/CROSS/hospedagem-em-vps-unica-com-deploy-sh.md`, mesma data de decisão, 2019-04-02): o `cron` do servidor é quem chama `schedule:run`.
- Esta decisão é **substituída** por `fila-redis-com-worker-dedicado-para-lembretes.md` (mesmo módulo).

---

## O Que Foi Identificado

O lembrete de consulta nasceu como um comando Artisan (`lembretes:enviar`), agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos. O cron do servidor chama `schedule:run` a cada minuto (`scripts/crontab`, `48fa4b5`). O comando percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora, uma conexão SMTP por mensagem, e grava `lembrete_enviado_em`. Não havia fila, nem trava contra execuções sobrepostas.

O primeiro registro é a ata do kickoff (2019-04-02), que só diz "Lembretes: comando agendado no cron (detalhes com a Juliana)". A escolha de enviar de forma síncrona está no Slack de 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael). Foi implementada em `2187466` (2019-06-04). Em 2020-02-10 o comando levou 14 minutos, a execução seguinte começou antes de a anterior acabar e pacientes receberam o lembrete duas ou três vezes (Slack 2020-02-11). A decisão foi substituída seis dias depois, em `d79772d` (2020-02-17).

## Por Que Isto Pode Merecer um ADR

- **Impacto**: define como o lembrete sai (processo, concorrência, idempotência). Foi a causa direta do incidente de duplicidade de fevereiro de 2020.
- **Trade-offs**: simples e sem infraestrutura extra (sem Redis nem worker), mas o tempo de execução cresce com o número de clínicas e o SMTP lento trava o comando inteiro.
- **Complexidade**: baixa (1 comando, 1 Mailable).
- **Conhecimento do Time**: explica por que hoje existe `lembretes:enfileirar` + job, e a origem da trava de cache e do `withoutOverlapping`.
- **Implicações Futuras**: a escala assumida ("3 clínicas, 20 segundos") não valia mais em 2020 e é o tipo de premissa que o ADR deve registrar.
- **Contexto Temporal**: durou 8 meses (2019-06-04 a 2020-02-17). Score abaixo do corte de 100 porque a decisão não está mais no código: pontuada como infraestrutura crítica de domínio (lembrete é item do MVP e da proposta de valor), base 70, mais escopo 10, custo de mudança 10 e conhecimento 5. Ela entra por ser decisão substituída (ciclo de vida do ADR), não por score alto.

## Evidências no Codebase

### Arquivos-Chave
- [`app/Console/Commands/EnviarLembretes.php`](../../../../../app/Console/Commands/EnviarLembretes.php) - removido do HEAD; caminho como estava em `2187466` (criação), `4115d91` e `d79772d` (remoção)
  - comando síncrono, enviava dentro do laço
- [`scripts/crontab`](../../../../../scripts/crontab) - `48fa4b5` (2019-06-25); removido junto com a VPS em `cad4e26` (2021-06-08). Caminho como estava no commit.
- [`app/Mail/LembreteConsulta.php`](../../../../../app/Mail/LembreteConsulta.php) - removido em `850b301`; caminho como estava no commit
- [`tests/Feature/LembretesTest.php`](../../../../../tests/Feature/LembretesTest.php) - `136dc02` (2019-09-18), removido em `827b1b7` (2022-06-28); caminho como estava no commit
- [`app/Console/Kernel.php`](../../../../../app/Console/Kernel.php) - no HEAD agenda `lembretes:enfileirar` com `withoutOverlapping()`

### Evidência de Código
```php
// app/Console/Kernel.php, antes de d79772d
$schedule->command('lembretes:enviar')->everyTenMinutes();
// depois de d79772d
$schedule->command('lembretes:enfileirar')->everyTenMinutes()->withoutOverlapping();
```

### Análise de Impacto
- Introduzido: `2187466` (2019-06-04, "lembrete de consulta por email")
- Modificado: `4115d91` (2019-07-05, ignora agendamento cancelado), `136dc02` (2019-09-18, testes), `5f57d55` (2019-12-10, upgrade Laravel 6, toca o projeto todo)
- Substituído: `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`)
- Afeta: LEMBRETES, AGENDA (coluna `lembrete_enviado_em`), CROSS (cron da VPS)
- Temas: "lembrete duplicado", "execução de 14 min", "SMTP lento"

### Alternativas (se observável)
- `withoutOverlapping` como paliativo: proposto por Rafael (Slack 2020-02-11 09:30) e rejeitado como solução única por Juliana ("resolve a duplicação, não o tempo"). Acabou entrando junto com a fila.
- Alternativas ao cron e ao envio síncrono em 2019: nenhuma registrada.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Entregar o lembrete do MVP (ata 2019-04-02, seção 1) com o mínimo de infraestrutura.
- Por que esta abordagem foi escolhida? Parcialmente: "por enquanto síncrono mesmo, são 3 clínicas" (Slack 2019-06-03). [NEEDS INPUT: por que cron+comando em vez de fila já em 2019 (a ata diz "detalhes com a Juliana", sem registro da conversa).]
- Que alternativas foram consideradas? [NEEDS INPUT: nenhuma alternativa registrada para 2019.]
- Quais são as consequências de longo prazo? Duplicidade e atraso a partir de 2020-02 (Slack 2020-02-11); resolvida por D09.

## Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2: "Lembretes: comando agendado no cron (detalhes com a Juliana)"; seção 1: "lembrete do atendimento para o paciente por e-mail".
- `contexto/slack/arquitetura.md` 2019-06-03 15:40 e 15:42: "lembrete por e-mail pronto. comando `lembretes:enviar` no cron a cada 10 min..." e "por enquanto síncrono mesmo, são 3 clínicas".
- `contexto/slack/arquitetura.md` 2020-02-11 09:14 a 09:36: o incidente, "quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos", "o envio é síncrono, uma conexão smtp por e-mail".
- `docs/ARQUITETURA.md`, seção Lembretes (`dd800dc`/`fd9a487`): descreve o fluxo síncrono e o `lembretes:enviar` no Kernel a cada 10 minutos.

## Divergências entre Fontes

- `docs/ARQUITETURA.md` ainda descreve o envio síncrono e não menciona fila nem SMS/WhatsApp (nunca foi atualizado depois de 2019-07); o código de hoje usa fila e outros canais.
- Ata (2019-04-02) cita só "comando agendado no cron"; o "síncrono" é do Slack (2019-06-03), dois meses depois: a data da decisão da ata cobre o cron, a do Slack cobre o síncrono.

## ADRs Potenciais Relacionados

- **superseded by** `must-document/LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md` (`d79772d`; Slack 2020-02-11/12)
- **relates to** `must-document/CROSS/hospedagem-em-vps-unica-com-deploy-sh.md` (cron do servidor, `48fa4b5`)
- **relates to** `must-document/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md` (o e-mail enviado por este comando ficou registrado lá como estado anterior; a troca para SMS foi decidida em 2020-03-10)

## Notas Adicionais

Dimensão pontuada honestamente: sem o caráter de "substituída", isto ficaria abaixo de 75 e iria para descartadas. A inclusão é pela regra do desafio de cobrir decisões desfeitas. Sugestão ao coordenador: pode ser fundida como "estado anterior" de D09 se o corte para 8 a 16 exigir, mas a instrução desta rodada é mantê-la própria.
