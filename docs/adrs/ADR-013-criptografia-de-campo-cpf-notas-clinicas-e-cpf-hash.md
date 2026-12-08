# ADR-013: Criptografia de campo para CPF e notas clínicas, com hash para busca por CPF
**Status:** Accepted
**Data:** 2022-05-04

## Contexto e Problema

Ao consultar a DPO (consultoria externa) sobre unificar os dados das clínicas, a resposta de 2022-05-03 foi que a unificação não é proibida pela LGPD, mas tira a proteção que "vem de graça" da separação física. A DPO pediu: (1) criptografia em nível de campo, feita pela aplicação, para notas clínicas e CPF; (2) manutenção da criptografia de disco do banco gerenciado, que sozinha não basta; (3) para a busca por CPF, um hash com chave secreta guardado ao lado do dado, com a chave mantida separada do banco; (4) unificar só depois da criptografia em produção e dos dados existentes convertidos.

Rafael aceitou por escrito em 2022-05-04. A ata de 2022-05-20 repete as condições e especifica o cast `encrypted` do Laravel e o `cpf_hash` como HMAC-SHA256 com chave própria. A implementação ocorreu entre 2022-05-10 e 2022-05-24, e a ata registra os campos cifrados em produção desde 17/05.

## Opções Consideradas

- **Criptografia de campo pela aplicação, com hash com chave para busca por CPF** (adotada, orientação da DPO).
- **Apenas criptografia de disco do banco gerenciado**: a DPO afirmou que "não basta".
- **Needs Input:** quais outras alternativas foram consideradas (por exemplo, criptografia na coluna pelo banco, KMS, tokenização)? Nenhuma fonte as cita.

## Decisão

Opção escolhida: criptografia de campo feita pela aplicação para o CPF do paciente e para as notas clínicas do agendamento, mais um hash HMAC-SHA256 do CPF (apenas dígitos), indexado e calculado com chave própria, separada da chave de criptografia, usado para buscar paciente por CPF por igualdade. Os dados existentes foram convertidos por um comando idempotente, que pula o que já está cifrado. A decisão é pré-condição da unificação dos dados em um único schema.

O e-mail da DPO define os requisitos do hash (chave secreta, mesmo resultado para o mesmo CPF, sem permitir voltar ao número), e o HMAC atende a eles; a ata nomeia as escolhas. **Needs Input:** por que o cast `encrypted` do Laravel e o SHA-256, e não outras implementações? As fontes não dizem.

## Consequências

### Positivas

- Compensa a perda do isolamento físico entre clínicas: o conteúdo dos dois campos no banco é ilegível sem a chave.
- A busca por CPF continua possível sem decifrar a base, pelo hash.
- A chave do hash é uma configuração própria (`CPF_HASH_KEY`, em `config/app.php`), separada da chave da aplicação. A DPO pediu que ela ficasse separada do banco; onde ela fica em produção as fontes não mostram (ver o Needs Input de gestão das chaves).

### Negativas

- CPF e notas clínicas não são pesquisáveis no banco; a busca por CPF só funciona por igualdade exata.
- Pelo código, CPF e notas clínicas são cifrados com o cast `encrypted` (`app/Models/Paciente.php` e `app/Models/Agendamento.php`), que usa a chave da aplicação: sem ela os campos não podem ser lidos.
- No banco, esses campos aparecem cifrados, e a busca por CPF compara a coluna `cpf_hash`, não o CPF.
- **Needs Input:** gestão das chaves em produção, rotação e backup, e confirmação de que a conversão dos dados existentes rodou em todos os schemas, do RIPD atualizado e da restrição de acesso direto ao banco; nenhuma fonte confirma.

## Divergências entre Fontes

- **Algoritmo do hash.** E-mail da DPO: "um hash com chave", sem algoritmo. Ata de 2022-05-20 e código: HMAC-SHA256. Adotadas a ata e o código, por nomearem o algoritmo e serem consistentes entre si; nenhuma fonte dá o motivo.
- **Datas.** O primeiro commit (2022-05-10) antecede a ata (2022-05-20). Adotado o e-mail de 2022-05-04 como data da decisão, por ser o registro mais antigo de aceitação; a ata consolida o que já estava implementado.
- **Chave separada.** A DPO pede a chave do hash separada do banco. O código a separa da chave da aplicação por configuração própria; o armazenamento em produção não é verificável pelo repositório.

## Evidências

**Commits**
- `1be1d22` 2022-05-10 feat: criptografia de cpf e notas clínicas
- `98ff77d` 2022-05-12 feat: busca de paciente por cpf com hash
- `1896d92` 2022-05-17 chore: comando para criptografar dados existentes
- `0b019de` 2022-05-24 test: criptografia de campos e busca por cpf
- `827b1b7` 2022-06-28 refactor: remove schema por clínica

**Arquivos**
- `app/Models/Paciente.php`
- `app/Models/Agendamento.php`
- `app/Criptografia/HashCpf.php`
- `config/app.php`
- `app/Console/Commands/CriptografarDadosPacientes.php`

**Rastros**
- `contexto/emails/2022-05-03-dpo-criptografia.md`
- `contexto/atas/2022-05-20-reuniao-tenancy.md`
