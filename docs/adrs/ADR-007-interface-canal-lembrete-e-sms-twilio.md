# ADR-007: Interface de canal plugável para lembretes e SMS via Twilio no lugar do e-mail
**Status:** Accepted
**Data:** 2020-03-10
**amended by:** [ADR-016: WhatsApp (Cloud API da Meta, direto) como canal principal de lembrete, com fallback para SMS e opt-in](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)
**depends on:** [ADR-006: Fila Redis com worker dedicado e um job por lembrete](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e Problema

O MVP combinou com as três clínicas parceiras que o paciente receberia o lembrete do atendimento por e-mail, usando o SMTP do provedor da VPS (ata do kickoff de 2019, seções 1 e 2). Foi implementado em `2187466` (2019-06-04). Por que e-mail e não SMS em 2019: **Needs Input:** a ata só lista "por e-mail" no escopo do MVP, sem comparar canais.

Em 2020-03-10, no Slack #arquitetura, Helena trouxe que 6 clínicas diziam que o paciente não lia e-mail, com faltas de 22% em fevereiro na Odonto Vila Mariana. Rafael concluiu que "ficar só no e-mail não resolve as faltas" e decidiu por SMS com provedor externo. Helena pediu para "deixar preparado" para um dia ter WhatsApp, e Rafael definiu que o job de lembretes não chama o fornecedor direto: ele depende de uma interface de canal, e o e-mail e o SMS são duas implementações dela.

A escolha do canal ficou simples: um canal para todas as clínicas, definido por configuração de ambiente, e não por clínica.

## Opções Consideradas

1. **Interface de canal plugável com SMS via Twilio (escolhida):** o job envia por uma abstração; o e-mail vira uma implementação e o SMS outra.
2. **Ficar só no e-mail, com mais lembretes (24h e 2h):** rejeitada na conversa de 2020-03-10 (10:12 a 10:15).
3. **WhatsApp oficial já em 2020:** adiado por ser "bem burocrático" (Juliana, 10:10); a interface foi o modo de deixar o caminho pronto.

Escolha do canal por clínica (Juliana, 10:25) também foi levantada e adiada. Outros provedores de SMS além do Twilio: **Needs Input:** só se registra que Rafael "olhou o Twilio" (API simples, número brasileiro); não há comparação de provedores nem custo registrado, apenas "uns centavos, te mando a planilha" de Marcos em 2020-03-11.

## Decisão

Opção escolhida: interface de canal plugável com SMS via Twilio, porque o e-mail não resolvia as faltas e a interface evita que o job dependa de um fornecedor ("quando vier whatsapp é só mais uma", Rafael, 10:24). O Twilio foi escolhido por ter API simples e número brasileiro. Um único canal vale para todas as clínicas, configurado no `.env`.

O SMS entrou em produção nas 3 parceiras em 2020-03-16 (`ecca671`), data em que o padrão de `LEMBRETES_CANAL` passou de e-mail para SMS. O e-mail permaneceu como implementação da interface e só foi removido do código em `5b4aca3` (2023-12-05). Por que a remoção só ocorreu em 2023-12: **Needs Input:** `5b4aca3` não tem rastro em `contexto/` e a mensagem não explica.

## Consequências

### Positivas

- A interface foi o ponto de extensão que permitiu acrescentar o WhatsApp em 2023 "quase sem mexer no job" (Slack geral, 2023-09-12 10:05; Juliana: "a interface de 2020 se pagou").
- O job fica desacoplado do fornecedor de SMS.
- A interface passou a ter outras implementações além de e-mail e SMS: um canal de log para desenvolvimento (`8e6ba6a`, 2020-07-08), com testes dos canais em `4c4d6a8` (2020-05-06).

### Negativas

- Abstração antecipada para um canal (WhatsApp) que só chegou três anos depois.
- Dependência de um fornecedor para SMS; o SMS é caro por mensagem (Rafael, 2023-09-12).
- Um canal único para todas as clínicas, com credenciais globais no `.env`; a escolha por clínica, adiada em 2020, não aparece retomada nas fontes.
- Paciente sem telefone e sem WhatsApp fica sem lembrete, porque a cadeia atual só tem WhatsApp e SMS. **Needs Input:** isso foi consequência aceita ou não considerada?

## Divergências entre Fontes

- **Assinatura da interface:** o Slack de 2020-03-10 10:24 descreve a interface só com o envio; o código no HEAD tem também identificação do canal e verificação de aceitação, acrescentadas em `16d93d2` (2023-09-12). Adotado o código no HEAD para o estado atual e o Slack para a decisão original, pois é evolução, não conflito.
- **Saída do e-mail:** o Slack de 2020-03-10 10:24 ("o e-mail vira só uma implementação") mostra que a troca de canal não removeu o e-mail, mas quem lê só a conversa pode supor que ele saiu em 2020. Adotado o histórico git (`5b4aca3`, 2023-12-05), que registra a remoção real.
- **`docs/ARQUITETURA.md`:** diz que os pacientes "só recebem os lembretes por e-mail", o que está desatualizado. Adotados o código e o Slack, por serem posteriores e mais próximos do comportamento real.

## Evidências

Commits:
- `2187466` 2019-06-04 lembrete de consulta por email
- `850b301` 2020-03-10 interface de canal pros lembretes
- `8aad430` 2020-03-12 canal de sms (twilio)
- `ecca671` 2020-03-16 config dos lembretes no env
- `13eb367` 2020-09-09 corrige telefone sem ddd no sms
- `16d93d2` 2023-09-12 feat: whatsapp como canal principal com fallback para sms
- `5b4aca3` 2023-12-05 chore: remove canal de e-mail dos lembretes

Arquivos:
- `app/Lembretes/CanalLembrete.php`
- `app/Lembretes/Canais/SmsTwilio.php`
- `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`)
- `app/Mail/LembreteConsulta.php` (removido em `850b301`)
- `config/lembretes.php`

Rastros:
- `contexto/slack/arquitetura.md` (2020-03-10 10:02 a 10:31; 2020-03-11 14:10 a 14:15; 2020-03-16 11:45)
- `contexto/slack/geral.md` (2023-09-12 10:05 e 10:06)
- `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2)
- `docs/ARQUITETURA.md`
