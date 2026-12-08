# ADR-016: WhatsApp (Cloud API da Meta, direto) como canal principal de lembrete, com fallback para SMS e opt-in
**Status:** Accepted
**Data:** 2023-09-12
**amends:** [ADR-007: Interface de canal plugável para lembretes e SMS via Twilio no lugar do e-mail](ADR-007-interface-canal-lembrete-e-sms-twilio.md)
**depends on:** [ADR-006: Fila Redis com worker dedicado e um job por lembrete](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e Problema

Os lembretes de atendimento saíam por SMS (via Twilio), depois de o e-mail ter sido abandonado em 2020. O objetivo é reduzir as faltas: em 2020, ainda com e-mail, a Odonto Vila Mariana mediu faltas de 22% em fevereiro (Slack #arquitetura 2020-03-10 10:03); no piloto de 2023, Rafael registra queda de 18% para 11% e diz que "o SMS é o 18% do piloto" (Slack #geral 2023-09-12 10:02 e 10:18). Em 2023-09-12 Rafael anunciou no Slack que o WhatsApp passava a ser o canal principal em todas as clínicas, com SMS de fallback. O piloto de julho e agosto de 2023, com 40 clínicas, levou as faltas de 18% para 11%. O custo por mensagem do SMS e a menor taxa de leitura foram os motivos citados por Rafael.

A janela da decisão tem três pontos: o piloto (julho e agosto) não deixou commit nem rastro anterior ao anúncio; o primeiro commit do canal é `174d1ba` (2023-09-05), uma semana antes do anúncio; a cadeia com fallback entrou em `16d93d2` (2023-09-12), no mesmo dia do anúncio. A data da decisão é a do anúncio.

O WhatsApp só é usado para o paciente que deu aceite (opt-in), registrado no cadastro do paciente. Sem aceite, ou se o envio falhar, o lembrete sai por SMS "como antes". Se nenhum canal enviar, o job de lembrete falha e volta para a fila. O motivo do opt-in: **Needs Input:** o opt-in foi exigência da Meta, da LGPD ou decisão de produto? O anúncio só diz que o WhatsApp vai apenas para quem aceitou.

## Opções Consideradas

1. **Cloud API da Meta direta, com SMS de fallback (escolhida).**
2. **BSP (intermediário oficial do WhatsApp) em vez da Cloud API direta.** Thiago levantou a opção em 2023-09-12 10:20.
3. **Continuar só com SMS.** Thiago levantou a opção em 2023-09-12 10:15.

## Decisão

Opção escolhida: Cloud API da Meta, chamada diretamente, como canal principal, com SMS como segundo elo de uma cadeia configurável de canais. O WhatsApp entra como mais uma implementação da interface de canal de lembrete, o que, nas palavras de Marcos (Slack #geral 2023-09-12 10:05), fez com que "quase não mexemos no job".

Razões registradas no Slack: o SMS é caro por mensagem e menos lido (Rafael, 10:18). Sobre o BSP, Juliana disse (10:24) que os dois avaliados "cobram por mensagem em cima do que a meta já cobra" e que seria "mais um intermediário guardando dado de paciente". A Cloud API direta "ficou simples": template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (Rafael, 10:25). Quais BSPs foram avaliados e quais preços foram comparados: **Needs Input:** nomes dos BSPs, custo por mensagem do SMS e do WhatsApp; o Slack só traz afirmações qualitativas.

## Consequências

### Positivas

- Faltas de 18% para 11% no piloto com 40 clínicas (Slack, 2023-09-12).
- Menos custo e menos intermediário com dado de paciente do que com BSP, segundo Juliana.
- Reaproveita a interface de canal de 2020 e o mesmo job de lembrete, com pouca mudança.

### Negativas

- Dependência da Meta: template aprovado, token e versão da API fixada em configuração. A responsabilidade operacional é da equipe, sem BSP.
- O fallback para SMS mantém o Twilio em uso.
- Paciente sem aceite de WhatsApp e sem telefone fica sem lembrete: desde `16d93d2` a cadeia é só `whatsapp` e `sms` (`config/lembretes.php`), e quando nenhum canal aceita o paciente o `CanalComFallback` lança `FalhaNoEnvioDoLembrete` e o job é retentado (`$tries = 3`). A classe do canal de e-mail, que já não era selecionável, foi apagada depois em `5b4aca3` (2023-12-05). **Needs Input:** esse efeito foi considerado e aceito?
- O aceite de WhatsApp só pode ser registrado no painel: "no app entra na próxima versão" (Beatriz, Slack #geral 2023-09-12 10:09).

## Divergências entre Fontes

- **Data.** O anúncio no Slack (2023-09-12) é a data adotada, porque é o único registro da adoção como canal principal e coincide com o commit `16d93d2`, do mesmo dia, que monta a cadeia WhatsApp e SMS. O código a precede: `174d1ba` (2023-09-05) e `e1dc55f` (2023-09-06, opt-in). O piloto de julho e agosto não tem commit correspondente. Como o piloto foi executado: **Needs Input:** branch, flag ou configuração usada no piloto de julho e agosto.
- **Abrangência.** O Slack diz "em todas as clínicas"; o código decide por paciente (aceite) e por driver configurável, não por clínica. Adotado o código para descrever o comportamento, e o Slack para a intenção.
- **Taxa de 18%.** A frase do Slack ("o SMS é o 18% do piloto") é ambígua. Foi tratada como a taxa de faltas anterior ao WhatsApp, sem confirmação.

## Evidências

Commits:
- `174d1ba` 2023-09-05 feat: canal de whatsapp pela cloud api
- `e1dc55f` 2023-09-06 feat: opt-in de whatsapp no cadastro do paciente
- `16d93d2` 2023-09-12 feat: whatsapp como canal principal com fallback para sms
- `0e38e8f` 2023-09-19 test: fallback dos canais de lembrete
- `5b4aca3` 2023-12-05 chore: remove canal de e-mail dos lembretes

Arquivos:
- `app/Lembretes/Canais/WhatsAppCloud.php`
- `app/Lembretes/CanalComFallback.php`
- `config/lembretes.php`
- `tests/Unit/CanalComFallbackTest.php`

Rastros:
- `contexto/slack/geral.md` (2023-09-12, 10:00 a 10:32: anúncio, piloto, alternativas, custo e BSP)
- `contexto/slack/arquitetura.md` (2020-03-10: WhatsApp adiado e interface preparada)
- `docs/ARQUITETURA.md`: sem menção ao WhatsApp
