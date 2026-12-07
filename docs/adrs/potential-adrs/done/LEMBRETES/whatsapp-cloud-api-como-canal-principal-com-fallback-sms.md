# ADR Potencial: WhatsApp (Cloud API da Meta, direto) como canal principal de lembrete, com fallback para SMS e opt-in

**Módulo**: LEMBRETES
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 110)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2023-09-12 (fonte: `contexto/slack/geral.md`, 2023-09-12 10:00, anúncio de Rafael)
**Situação no HEAD**: Vigente. Emenda a decisão de SMS via Twilio (D11)
**Janela da decisão**: o piloto rodou em julho e agosto de 2023 com 40 clínicas (Slack 2023-09-12 10:02), sem commit nem rastro anterior ao anúncio; primeiro commit `174d1ba` (2023-09-05); anúncio e commit da cadeia com fallback em 2023-09-12 (`16d93d2`); teste `0e38e8f` (2023-09-19). A adoção como canal principal é a do anúncio.

---

## Contexto de ADRs Existentes

ℹ️ **DECISÕES RELACIONADAS**

- Emenda `must-document/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md` (D11): o SMS passa a fallback.
- Depende de `must-document/LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md` (o job é o mesmo; "quase não mexemos no job").

---

## O Que Foi Identificado

Em 2023-09-12 Rafael anunciou: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback". O WhatsApp só vai para o paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS "como antes". Números do piloto (40 clínicas, julho e agosto): faltas de 18% para 11%. Marcos: entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job".

No código: `WhatsAppCloud` chama a Graph API da Meta (`graph.facebook.com/{versão}/{phone_number_id}/messages`) com template aprovado e uma chamada HTTP por lembrete; `CanalComFallback` percorre a cadeia `['whatsapp', 'sms']` de `config/lembretes.php` e lança `FalhaNoEnvioDoLembrete` se nenhum canal enviar (o job então reentra na fila); `FabricaDeCanais` monta a cadeia; `aceita_whatsapp` é coluna de `pacientes` (default `false`) editada no painel (o app do paciente "na próxima versão", Beatriz).

## Por Que Isto Pode Merecer um ADR

- **Impacto**: muda o canal de todos os pacientes de todas as clínicas e introduz um fornecedor (Meta) com dado de paciente trafegando.
- **Trade-offs**: SMS é caro por mensagem e menos lido (Rafael), mas WhatsApp exige template aprovado e dependência da Meta. Sem BSP: menos custo e menos intermediário, mais responsabilidade operacional.
- **Complexidade**: média (cadeia, opt-in, template, token).
- **Conhecimento do Time**: quem mexe em lembrete ou em cadastro de paciente deve conhecer a cadeia e o opt-in.
- **Implicações Futuras**: paciente sem `aceita_whatsapp` e sem telefone fica sem lembrete (o e-mail saiu em `5b4aca3`); versão da API da Meta fixa em config (`WHATSAPP_API_VERSION`, padrão `v18.0`).
- **Contexto Temporal**: estável há ~3,2 anos. Score: Step 0 domínio (canal ao paciente, base 70) + escopo 15 + custo de mudança 10 + conhecimento 15 = 110.

## Evidências no Codebase

### Arquivos-Chave
- [`app/Lembretes/Canais/WhatsAppCloud.php`](../../../../../app/Lembretes/Canais/WhatsAppCloud.php) - `aceita()` exige `aceita_whatsapp` e telefone
- [`app/Lembretes/CanalComFallback.php`](../../../../../app/Lembretes/CanalComFallback.php) e [`app/Lembretes/FabricaDeCanais.php`](../../../../../app/Lembretes/FabricaDeCanais.php)
- [`config/lembretes.php`](../../../../../config/lembretes.php) - `'canais' => ['whatsapp', 'sms']`
- [`database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`](../../../../../database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php) - opt-in (`e1dc55f`)
- [`tests/Unit/CanalComFallbackTest.php`](../../../../../tests/Unit/CanalComFallbackTest.php) - `0e38e8f`

### Evidência de Código
```php
// config/lembretes.php
'canais' => ['whatsapp', 'sms'],
```
```php
// app/Lembretes/Canais/WhatsAppCloud.php
public function aceita(Paciente $paciente): bool
{
    return $paciente->aceita_whatsapp && ! empty($paciente->telefone);
}
```

### Análise de Impacto
- Introduzido: `174d1ba` (2023-09-05, canal pela Cloud API)
- Modificado: `e1dc55f` (2023-09-06, opt-in `aceita_whatsapp` no cadastro), `16d93d2` (2023-09-12, cadeia com fallback e `FabricaDeCanais`), `0e38e8f` (2023-09-19, teste do fallback)
- Removeu do caminho anterior: `5b4aca3` (2023-12-05, remove o canal de e-mail)
- Afeta: LEMBRETES, PAINEL (checkbox no cadastro do paciente: `resources/views/pacientes/index.blade.php`, `show.blade.php`), AGENDA/cadastro (`Paciente`), API (aceite no app "na próxima versão")
- Temas: "canal principal", "fallback", "opt-in", "piloto 18% para 11%"

### Alternativas (se observável)
Registradas em `contexto/slack/geral.md` 2023-09-12:
- Ficar só no SMS (Thiago 10:15): rejeitada porque o SMS é caro por mensagem e menos lido (Rafael 10:18).
- BSP em vez de Cloud API direta (Thiago 10:20): "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana 10:24). Cloud API direta "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael 10:25).

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Faltas (22% em 2020 com e-mail; 18% com SMS; 11% com WhatsApp no piloto).
- Por que esta abordagem foi escolhida? Ver "Alternativas".
- [NEEDS INPUT: quais BSPs foram avaliados, preços comparados e o custo por mensagem do SMS e do WhatsApp; só há afirmações qualitativas.]
- [NEEDS INPUT: por que o opt-in `aceita_whatsapp` (exigência da Meta, LGPD ou decisão de produto); o anúncio só diz que "o whatsapp só vai pra paciente com aceite".]
- [NEEDS INPUT: como o piloto de julho e agosto foi executado (40 clínicas), pois o primeiro commit do canal é de 2023-09-05; faltam branch, flag ou configuração anterior.]
- [NEEDS INPUT: por que a remoção do e-mail (`5b4aca3`) só ocorreu em 2023-12-05, três meses depois.]
- Consequências de longo prazo: dependência da Meta (template, token, versão da API); fallback para SMS mantém o Twilio vivo.

## Rastros

- `contexto/slack/geral.md` 2023-09-12 10:00 a 10:32 (anúncio, piloto, alternativas, custo, BSP, divulgação "nas clínicas do piloto").
- `contexto/slack/geral.md` 2023-09-12 10:05 e 10:06: reaproveitamento da interface de 2020.
- `contexto/slack/arquitetura.md` 2020-03-10 10:10 a 10:22: WhatsApp adiado ("bem burocrático") e interface preparada.
- `docs/ARQUITETURA.md`: nenhuma menção (só e-mail).

## Divergências entre Fontes

- Datas: o anúncio (rastro) é 2023-09-12; o primeiro commit do canal é `174d1ba` de 2023-09-05, uma semana antes; o opt-in `e1dc55f` é de 2023-09-06. O piloto de julho e agosto (Slack) não tem commit correspondente em `git log` (nenhum commit sobre WhatsApp antes de 2023-09-05). Data da Decisão = anúncio, mas a implementação precedeu o anúncio.
- Slack 2023-09-12 10:18 diz "o SMS é o 18% do piloto" (ambíguo: parece taxa de faltas na fase com SMS). Tratado como a taxa de faltas anterior ao WhatsApp, mas não confirmado.
- Slack 2023-09-12: "em todas as clínicas"; o código controla por paciente (`aceita_whatsapp`) e por driver (`LEMBRETES_WHATSAPP_DRIVER`, padrão `log`), não por clínica.
- O mapping lista `5b4aca3` como commit de D12; aqui ele é tratado como remoção de D10 (e-mail), e só indiretamente consequência de D12.

## ADRs Potenciais Relacionados

- **amends** `must-document/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md` (Slack 2023-09-12; `16d93d2`)
- **depends on** `must-document/LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md` ("quase não mexemos no job")
- **relates to** (histórico) a saída final do e-mail como canal (`16d93d2` tira o `EmailCanal` do bind; `5b4aca3`, 2023-12-05, remove o arquivo), registrada como estado anterior em `must-document/LEMBRETES/interface-canal-lembrete-e-sms-twilio.md`

## Notas Adicionais

O Slack de 2023-09-12 10:09 informa que o aceite fica no cadastro do paciente no painel e entra no app na próxima versão; o módulo API/PAINEL pode ter detalhes. O contexto do módulo CROSS não tem potential ADR de Meta/Twilio como dependência externa.
