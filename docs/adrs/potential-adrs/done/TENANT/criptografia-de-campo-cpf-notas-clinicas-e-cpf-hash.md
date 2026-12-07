# ADR Potencial: Criptografia de campo (`cpf` e `notas_clinicas`) e `cpf_hash` para busca por CPF

**Módulo**: TENANT
**Categoria**: Segurança
**Prioridade**: Documentar Obrigatoriamente (Score: 120)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2022-05-04 (fonte: contexto/emails/2022-05-03-dpo-criptografia.md). A DPO recomendou em 2022-05-03; Rafael aceitou por escrito em 2022-05-04 ("Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu").
**Janela da decisão**: 2022-05-03 (e-mail da DPO, primeiro registro) até 2022-05-24 (`0b019de`, testes; último commit que implementa). Primeiro commit: `1be1d22` (2022-05-10).
**Situação no HEAD**: Vigente. Pré-condição de [Schema único com `tenant_id`](./schema-unico-com-tenant-id-e-escopo-global.md).
**Categoria Step 0**: nenhuma das quatro universais; infraestrutura crítica de domínio (proteção de dado de saúde sob a LGPD), base 70.

---

## Contexto de ADRs Existentes

Nenhum ADR formal em `docs/adrs/ADR-*.md` até esta rodada.

## O Que Foi Identificado

A DPO (Paula Mendes, consultoria externa) respondeu em 2022-05-03 à consulta sobre unificar os dados das clínicas: unificar não é proibido pela LGPD, mas tira a proteção que "vem de graça" da separação. Pediu (1) criptografia em nível de campo, pela aplicação, de notas clínicas e CPF; (2) manter a criptografia de disco do banco gerenciado, que não basta; (3) para a busca por CPF, guardar ao lado dele uma "impressão digital" (hash com chave secreta, mantida separada do banco, como a chave de criptografia); (4) unificar só depois da criptografia em produção e dos dados existentes convertidos. Rafael aceitou no dia seguinte, e a ata de 2022-05-20 repete as condições com a especificação "cast `encrypted` do Laravel" e "`cpf_hash` (HMAC-SHA256 com chave própria)".

Implementação: `1be1d22` (2022-05-10, casts `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas`; coluna `cpf` vira `text`), `98ff77d` (2022-05-12, `HashCpf` com `hash_hmac('sha256', ...)`, coluna `cpf_hash` indexada, `CPF_HASH_KEY` em `config/app.php`, busca por CPF), `1896d92` (2022-05-17, comando `pacientes:criptografar` para dados existentes, que iterava os schemas) e `0b019de` (2022-05-24, testes). A ata diz que os casts e o `cpf_hash` estavam em produção desde 17/05. `827b1b7` (2022-06-28) reescreveu o comando para a base unificada.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: dois campos sensíveis (CPF de pacientes e notas clínicas dos agendamentos), o cadastro, a busca e o seed; o conteúdo no banco passou a ser ilegível sem a chave.
- **Trade-offs**: CPF e notas não são pesquisáveis no banco (só pela busca exata via `cpf_hash`); a chave `APP_KEY` passa a ser crítica para ler os dados; busca por CPF só por igualdade.
- **Complexidade**: média; casts, hook `saving` que recalcula `cpf_hash`, comando de conversão idempotente (`jaCriptografado`).
- **Conhecimento do Time**: quem for escrever consulta, relatório ou migration sobre `cpf` e `notas_clinicas` precisa saber que o valor no banco está cifrado e que a busca usa o `cpf_hash`.
- **Implicações Futuras**: rotação de chaves não está descrita nas fontes (ver Perguntas).
- **Contexto Temporal**: estável há 4 anos e 7 meses (2022-05 a 2026-12).

## Evidências no Codebase

### Arquivos-Chave
- [`app/Models/Paciente.php`](../../../../../app/Models/Paciente.php) - cast `'cpf' => 'encrypted'`; hook `saving` que calcula `cpf_hash`; `cpf` e `cpf_hash` em `$hidden`.
- [`app/Models/Agendamento.php`](../../../../../app/Models/Agendamento.php) - cast `'notas_clinicas' => 'encrypted'`.
- [`app/Criptografia/HashCpf.php`](../../../../../app/Criptografia/HashCpf.php) - `hash_hmac('sha256', <apenas dígitos>, config('app.cpf_hash_key'))`.
- [`config/app.php`](../../../../../config/app.php) - `'cpf_hash_key' => env('CPF_HASH_KEY')`, separada de `APP_KEY`; [`.env.example`](../../../../../.env.example) tem uma chave fixa de desenvolvimento.
- [`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`](../../../../../database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php) e [`2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`](../../../../../database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php) (`string(64)`, nullable, `index`, não único).
- [`app/Console/Commands/CriptografarDadosPacientes.php`](../../../../../app/Console/Commands/CriptografarDadosPacientes.php) - converte dados existentes, pula o que já está cifrado.
- [`app/Http/Controllers/PacienteController.php`](../../../../../app/Http/Controllers/PacienteController.php) - busca por CPF via hash.
- [`tests/Feature/CriptografiaTest.php`](../../../../../tests/Feature/CriptografiaTest.php), [`tests/Unit/HashCpfTest.php`](../../../../../tests/Unit/HashCpfTest.php), [`tests/Feature/Painel/PacienteTest.php`](../../../../../tests/Feature/Painel/PacienteTest.php).

### Evidência de Código
```php
// app/Criptografia/HashCpf.php (98ff77d)
return hash_hmac('sha256', $digitos, (string) config('app.cpf_hash_key'));
```

### Análise de Impacto
- Introduzido: 2022-05-10 (`1be1d22`).
- Modificado: `98ff77d` (2022-05-12), `1896d92` (2022-05-17), `0b019de` (2022-05-24), `827b1b7` (2022-06-28, comando passa a operar na base unificada), `e1dc55f` (2023-09-06, mudou `Paciente.php` por outro motivo).
- Afeta: ~10 arquivos, 2 models, 1 comando, 2 migrations, testes.
- Temas: "criptografia de cpf e notas clínicas", "busca de paciente por cpf com hash", "criptografar dados existentes".

### Alternativas (observável)
- A DPO (e-mail 2022-05-03) descartou implicitamente confiar só na criptografia de disco do RDS ("não basta"). As demais alternativas (por exemplo, criptografia na coluna pelo Postgres, KMS, tokenização) não estão nas fontes.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Compensar a perda do isolamento físico ao unificar os dados (e-mail da DPO, itens 1 a 4).
- Por que esta abordagem foi escolhida? Foi a orientação da DPO, aceita por Rafael. [NEEDS INPUT: por que o cast `encrypted` do Laravel (AES com `APP_KEY`) e não outra solução; a ata só diz "cast `encrypted`".]
- Por que HMAC-SHA256 em particular? A DPO pediu "hash com chave"; a ata de 2022-05-20 especifica "HMAC-SHA256 com chave própria". [NEEDS INPUT: o motivo da escolha do SHA-256 e se houve comparação com outras opções não está em nenhuma fonte.]
- Onde e como a chave `CPF_HASH_KEY` (e a `APP_KEY`) é guardada em produção? A DPO pediu chave "separada do banco". No código é variável de ambiente. [NEEDS INPUT: gestão das chaves em produção, quem tem acesso, rotação e backup; nada no repositório nem nos rastros.]
- O que acontece ao rotacionar `APP_KEY` ou `CPF_HASH_KEY`? [NEEDS INPUT: nenhum comando ou procedimento no repositório.]
- O RIPD foi atualizado? Rafael prometeu avisar a Paula (e-mail 2022-05-04; ata 2022-05-20, "Avisar a Paula para atualizar o RIPD"). [NEEDS INPUT: nenhuma fonte confirma que foi feito.]
- A conversão dos dados existentes foi confirmada em todos os schemas antes da unificação? A ata de 2022-05-20 diz "falta confirmar" e atribui a Juliana (prazo 2022-05-27). [NEEDS INPUT: nenhum rastro da confirmação; o Slack 2022-06-27 registra só "contagens batendo" da cópia.]
- A restrição de acesso direto ao banco de produção, recomendada pela DPO, foi implementada? [NEEDS INPUT: sem rastro.]
- Outros dados sensíveis (e-mail, telefone, data de nascimento) ficaram fora de propósito? [NEEDS INPUT: as fontes só citam `cpf` e `notas_clinicas`.]

## ADRs Potenciais Relacionados
- depended on by (D06 depends on D07): [Schema único com `tenant_id` e escopo global](./schema-unico-com-tenant-id-e-escopo-global.md). Evidência: ata 2022-05-20, "Condição para a migração"; e-mail da DPO 2022-05-03, item 4.
- relates to: [Schema Postgres por clínica](./schema-postgres-por-clinica-com-search-path.md): `1896d92` converteu os dados schema a schema, ainda no modelo antigo.
- relates to: [Migração da VPS para a AWS](../CROSS/migracao-da-vps-para-aws.md) (criptografia de disco do RDS citada no e-mail).

## Rastros
- `contexto/emails/2022-05-03-dpo-criptografia.md`: orientação da DPO (itens 1 a 4, recomendações adicionais), resposta de Rafael em 2022-05-04 09:15 e encaminhamento ao time às 09:21.
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração": `cpf` e `notas_clinicas` com cast `encrypted`; `cpf_hash` (HMAC-SHA256 com chave própria); dados existentes convertidos; "já estão em produção desde 17/05"; "Falta confirmar que o comando de conversão rodou em todos os schemas sem pendência".
- `contexto/slack/arquitetura.md` 2021-08-10 11:08: bucket S3 com criptografia (outro assunto, não confundir com esta decisão).
- `docs/ARQUITETURA.md` não cita criptografia de campo (escrito em 2019).

## Divergências entre Fontes
- **Algoritmo do hash.** E-mail da DPO: "um hash com chave" (sem algoritmo). Ata: "HMAC-SHA256 com chave própria". Código: `hash_hmac('sha256', ...)`. Consistentes; só a ata e o código nomeiam o algoritmo, nenhuma fonte dá o porquê.
- **Datas.** O commit `1be1d22` (2022-05-10) vem antes da ata (2022-05-20); a decisão é do e-mail (2022-05-03/04), que a precede. A ata diz "em produção desde 17/05", compatível com `1896d92` (2022-05-17) e anterior aos testes `0b019de` (2022-05-24).
- **Escopo de dados.** O e-mail fala em "notas clínicas e CPF"; o código cifra `pacientes.cpf` e `agendamentos.notas_clinicas`. Sem conflito.
- **Chave separada.** A DPO pede a chave do hash separada do banco; o código a separa da `APP_KEY` por uma variável própria (`CPF_HASH_KEY`), mas o armazenamento em produção não é verificável pelo repositório.

## Notas Adicionais
- Data da Decisão: 2022-05-04, data da aceitação por Rafael no e-mail; a recomendação da DPO é de 2022-05-03. Ambas estão no mesmo rastro e dentro da janela.
- Pontuação: base 70 (infraestrutura crítica de domínio) + escopo 15 + custo de mudança 20 (reconverter dados e chaves) + conhecimento 15 = 120.
