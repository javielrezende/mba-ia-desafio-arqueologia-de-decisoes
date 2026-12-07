# ADR Potencial: Interface `CanalLembrete` (canal plugável) e SMS via Twilio no lugar do e-mail

**Módulo**: LEMBRETES
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 100)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2020-03-10 (fonte: `contexto/slack/arquitetura.md`, 2020-03-10 10:15 a 10:30)
**Situação no HEAD**: Vigente (a interface); emendada por D12, pois o SMS deixou de ser o canal principal e virou fallback
**Janela da decisão**: 2020-03-10 (`850b301`, interface) até 2020-09-09 (`13eb367`, último ajuste do SMS). Decisão tomada e primeiro commit no mesmo dia.

---

## Contexto de ADRs Existentes

ℹ️ **DECISÕES RELACIONADAS**

- Troca de canal (e-mail para SMS): o e-mail como canal (D10 do mapping) foi consolidado aqui como estado anterior, por decisão do checkpoint de 2026-12-07 (ver "Estado anterior: e-mail como canal (2019)").
- Emendada por `whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md` (D12).
- Depende de `fila-redis-com-worker-dedicado-para-lembretes.md` (o job que chama o canal).

---

## O Que Foi Identificado

Em 2020-03-10 Helena trouxe que 6 clínicas diziam que o paciente não lia e-mail, com faltas de 22% em fevereiro. Rafael decidiu por SMS com provedor externo ("olhei o Twilio, API simples e tem número brasileiro") e, atendendo ao pedido de Helena de "deixar preparado" para um dia ter WhatsApp, definiu que "o job não chama o Twilio direto": cria-se a interface `CanalLembrete` com `enviar($paciente, $mensagem)`, o e-mail vira uma implementação e o SMS outra. A escolha do canal ficou simples: "um canal pra todo mundo, configurado no .env", não por clínica.

Implementação: `850b301` (2020-03-10, interface e `EmailCanal`), `8aad430` (2020-03-12, `SmsTwilio`), `ecca671` (2020-03-16, `LEMBRETES_CANAL=sms`, credenciais no `.env`; SMS em produção nas 3 parceiras no mesmo dia, Slack 2020-03-16 11:45), `4c4d6a8` (2020-05-06, testes dos canais), `8e6ba6a` (2020-07-08, `LogCanal` para dev) e `13eb367` (2020-09-09, telefone sem DDD). No HEAD a interface tem `nome()`, `aceita()` e `enviar()`, e o `SmsTwilio` chama a API REST do Twilio por `Http` (sem o SDK).

## Estado anterior: e-mail como canal (2019)

- **Origem**: o MVP combinou com as três clínicas parceiras que o paciente receberia o lembrete por e-mail (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1: "lembrete do atendimento para o paciente por e-mail"), usando o SMTP do provedor da VPS (seção 2: "Envio de e-mail: SMTP do provedor da VPS por enquanto"). Implementado em `2187466` (2019-06-04) com `app/Mail/LembreteConsulta.php` e `resources/views/emails/lembrete.blade.php` (removidos em `850b301`). Por que e-mail e não SMS em 2019: [NEEDS INPUT: a ata só lista "por e-mail" no escopo do MVP, sem comparar canais.]
- **Gatilho da troca**: Slack #arquitetura 2020-03-10 10:02 a 10:15 (6 clínicas: "paciente não lê e-mail"; faltas de 22% em fevereiro na Odonto Vila Mariana; Rafael: "ficar só no e-mail não resolve as faltas. vamos de SMS").
- **Saída gradual do código**: `850b301` (2020-03-10) transformou o e-mail em `app/Lembretes/Canais/EmailCanal.php`; `ecca671` (2020-03-16) mudou o default de `LEMBRETES_CANAL` de `email` para `sms` em `config/lembretes.php`; até `16d93d2` (2023-09-12) o bind em `app/Providers/AppServiceProvider.php` ainda devolvia `EmailCanal` quando o canal não era `sms`; `EmailCanal` só foi removido em `5b4aca3` (2023-12-05, "remove canal de e-mail dos lembretes"). [NEEDS INPUT: por que a remoção só aconteceu em 2023-12; `5b4aca3` não tem rastro em `contexto/` e a mensagem não explica.]
- **Consequência em aberto**: paciente sem telefone e sem `aceita_whatsapp` fica sem lembrete, porque a cadeia só tem WhatsApp e SMS. [NEEDS INPUT: se isso foi uma consequência aceita ou não considerada.]
- `docs/ARQUITETURA.md` ainda diz que os pacientes "só recebem os lembretes por e-mail" (desatualizado).

## Por Que Isto Pode Merecer um ADR

- **Impacto**: ponto de extensão que permitiu acrescentar o WhatsApp em 2023 "quase sem mexer no job" (Slack 2023-09-12 10:05; Juliana: "a interface de 2020 se pagou").
- **Trade-offs**: abstração antecipada para um canal que só chegou três anos depois, contra o custo de trocar o job; dependência de um fornecedor (Twilio) para SMS.
- **Complexidade**: baixa a média.
- **Conhecimento do Time**: quem adiciona um canal ou mexe no job precisa conhecer `CanalLembrete`, `FabricaDeCanais` e `LogCanal`.
- **Implicações Futuras**: um canal para todas as clínicas, sem escolha por clínica; credenciais Twilio e Meta globais no `.env`.
- **Contexto Temporal**: interface estável há 6,7 anos; o SMS é o fallback desde 2023-09-12.
- **Score**: Step 0 domínio (notificação ao paciente é a proposta de valor, base 70) + escopo 10 + custo de mudança 10 + conhecimento 10 = 100. Duas decisões em um arquivo (interface e SMS/Twilio) foram deixadas juntas porque foram tomadas na mesma conversa e a escolha de Twilio é de pouca profundidade nos rastros.

## Evidências no Codebase

### Arquivos-Chave
- [`app/Lembretes/CanalLembrete.php`](../../../../../app/Lembretes/CanalLembrete.php) - a interface
- [`app/Lembretes/Canais/SmsTwilio.php`](../../../../../app/Lembretes/Canais/SmsTwilio.php) - implementação SMS
- [`app/Lembretes/Canais/LogCanal.php`](../../../../../app/Lembretes/Canais/LogCanal.php) - canal log para dev (`8e6ba6a`)
- [`app/Lembretes/FabricaDeCanais.php`](../../../../../app/Lembretes/FabricaDeCanais.php) e [`config/lembretes.php`](../../../../../config/lembretes.php) - escolha do canal por config
- [`app/Lembretes/Telefone.php`](../../../../../app/Lembretes/Telefone.php) - normalização do telefone (`13eb367`)
- [`app/Lembretes/Canais/EmailCanal.php`](../../../../../app/Lembretes/Canais/EmailCanal.php) - removido em `5b4aca3`; caminho como estava no commit

### Evidência de Código
```php
// app/Lembretes/CanalLembrete.php (HEAD)
interface CanalLembrete
{
    public function nome(): string;
    public function aceita(Paciente $paciente): bool;
    public function enviar(Paciente $paciente, string $mensagem): void;
}
```

### Análise de Impacto
- Introduzido: `850b301` (2020-03-10), `8aad430` (2020-03-12)
- Modificado: `ecca671` (2020-03-16), `4c4d6a8` (2020-05-06), `8e6ba6a` (2020-07-08), `13eb367` (2020-09-09); `16d93d2` (2023-09-12) acrescenta `nome()` e `aceita()` e a `FabricaDeCanais`
- Removido/substituído: o papel de canal principal do SMS passa ao WhatsApp em `16d93d2`; `EmailCanal` removido em `5b4aca3`
- Afeta: LEMBRETES (job, config, fábrica), CROSS (`.env`, credenciais)
- Temas: "paciente não lê e-mail", "canal plugável", "Twilio"

### Alternativas (se observável)
- Ficar no e-mail com mais lembretes (24h e 2h): rejeitada (Slack 2020-03-10 10:12 a 10:15).
- WhatsApp oficial em 2020: adiado como "bem burocrático" (Juliana, 10:10); deixar a interface pronta (Helena, 10:22).
- Escolha do canal por clínica (Juliana, 10:25): adiada, "por enquanto simples: um canal pra todo mundo, configurado no .env".
- Outros provedores de SMS além do Twilio: [NEEDS INPUT: só se registra que Rafael "olhou o Twilio"; não há comparação.]

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Paciente não lê e-mail, faltas de 22% (Slack 2020-03-10 10:03).
- Por que esta abordagem foi escolhida? Interface para o job não depender do fornecedor, "quando vier whatsapp é só mais uma" (Rafael 10:24); Twilio por API simples e número brasileiro.
- Que alternativas foram consideradas? Ver acima. [NEEDS INPUT: outros provedores de SMS e o custo comparado; Helena perguntou o custo e Marcos respondeu "uns centavos, te mando a planilha" (2020-03-11), sem número registrado.]
- Quais são as consequências de longo prazo? O SMS virou fallback e é caro por mensagem (Rafael, 2023-09-12). [NEEDS INPUT: se a escolha por clínica (adiada em 2020) chegou a ser retomada.]

## Rastros

- `contexto/slack/arquitetura.md` 2020-03-10 10:02 a 10:31; 2020-03-11 14:10 a 14:15; 2020-03-16 11:45.
- `contexto/slack/geral.md` 2023-09-12 10:05 e 10:06: a interface "se pagou".
- `docs/ARQUITETURA.md`: não cita canais nem Twilio (só e-mail).

## Divergências entre Fontes

- Slack 2020-03-10 10:24 descreve `CanalLembrete` com `enviar($paciente, $mensagem)`; o HEAD tem também `nome()` e `aceita()` (acrescentados em `16d93d2`, 2023-09-12). Evolução, não conflito.
- A interface foi criada no mesmo commit (`850b301`) em que o e-mail virou `EmailCanal`, mas o e-mail só saiu do código em `5b4aca3` (2023-12-05). Slack 2020-03-10 10:24 (Rafael: "o e-mail vira só uma implementação") mostra que a troca de canal não removeu o e-mail; quem lê só o Slack pode supor que ele saiu em 2020.
- `docs/ARQUITETURA.md` ainda fala só de e-mail.

## ADRs Potenciais Relacionados

- **amended by** `must-document/LEMBRETES/whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md` (`16d93d2`)
- **depends on** `must-document/LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md` (o job despacha para o canal)

## Notas Adicionais

O e-mail como canal (D10 do mapping) chegou a ter potential ADR próprio na Fase 2 e foi consolidado aqui no checkpoint com o usuário (2026-12-07), para manter o conjunto em 16: a decisão de trocar de canal foi tomada nesta mesma conversa (Slack 2020-03-10), e o e-mail nunca foi discutido como escolha própria (a ata de 2019 só o lista no escopo do MVP).
