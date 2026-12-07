# ADR Potencial: Busca de pacientes com Laravel Scout e Meilisearch (prova de conceito revertida)

**Módulo**: CROSS
**Categoria**: Tecnologia
**Prioridade**: Documentar Obrigatoriamente (Score: 100)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2023-05-09 (fonte: contexto/slack/geral.md)
**Janela da decisão**: 2023-05-09 (Slack, "fechado. vamos testar duas semanas") até 2023-06-06 (reverts `a9de541`, `307e564`, `c99efbb`). Commits que implementam: 2023-05-16 a 2023-05-18.
**Situação no HEAD**: Revertida em 2023-06-06 (`c99efbb`, `307e564`, `a9de541`). Nada de Scout ou Meilisearch resta no código.
**Categoria Step 0**: 1 (serviço de infraestrutura: Meilisearch). Pontuação é o piso da regra das categorias 1 a 4; ver Notas Adicionais.

---

## O Que Foi Identificado

Em 2023-05-09 as clínicas grandes reclamaram da busca de pacientes (nome com erro ou sem acento não achava). Marcos Teixeira e Thiago Fonseca propuseram testar Laravel Scout com Meilisearch; Rafael Lima aprovou como teste ("é teste. duas semanas e a gente decide"). Em 2023-05-16 entraram `a08461f` (Scout no model `Paciente`, `config/scout.php`, dependências), `0494bd3` (serviço `meilisearch` no compose, `getmeili/meilisearch:v1.1`, variáveis `SCOUT_DRIVER` e `MEILISEARCH_*`) e, em 2023-05-18, `8629f57` (indexação e uso no `PacienteController`).

Em 2023-05-24 o índice de uma clínica grande ficou desatualizado depois de um reinício do Meilisearch (Slack: "as atualizações daquela hora se perderam"). Em 2023-06-06 Marcos concluiu "não compensou" (mais um serviço para manter, diferença pequena para o volume atual) e três reverts desfizeram tudo: `a9de541`, `307e564` e `c99efbb`. O container foi desligado em 2023-06-07.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: um novo serviço de infraestrutura chegou a rodar com dados de pacientes de clientes reais (a "Serra Azul" cita o índice) e foi retirado.
- **Trade-offs**: busca tolerante a erro de digitação contra operar índice, reindexação, backup e alerta (Slack 2023-06-06 10:31).
- **Complexidade**: baixa no código (3 commits), mas com custo operacional.
- **Conhecimento do Time**: evita reabrir a mesma proposta sem saber o motivo da recusa.
- **Implicações Futuras**: Thiago (2023-06-06 10:32) sugere "melhorar o filtro por nome" no banco se a necessidade crescer.
- **Contexto Temporal**: viveu 4 semanas.

## Evidências no Codebase

### Arquivos-Chave (todos removidos; caminhos como estavam)
- `config/scout.php` - criado em `a08461f`, removido em `c99efbb`
- `docker-compose.yml` - serviço `meilisearch` e volume `meilidata` em `0494bd3`; removidos em `307e564` (o arquivo existe no HEAD sem o serviço)
- `app/Models/Paciente.php` e `app/Http/Controllers/PacienteController.php` - uso de Scout (`a08461f`, `8629f57`), revertidos em `c99efbb` e `a9de541`
- `README.md` - seção sobre a busca (`8629f57`, revertida)
- `.env.example` - `SCOUT_DRIVER=meilisearch` (`0494bd3`), revertido em `307e564`

### Evidência de Código
```yaml
# docker-compose.yml (0494bd3)
  meilisearch:
    image: getmeili/meilisearch:v1.1
    environment:
      MEILI_ENV: development
```

### Análise de Impacto
- Introduzido: 2023-05-16 (`a08461f`, `0494bd3`), 2023-05-18 (`8629f57`)
- Modificado: nenhuma outra mudança
- Revertido: 2023-06-06 (`a9de541`, `307e564`, `c99efbb`)
- Afeta: 7 arquivos, módulo PAINEL (busca) e infraestrutura
- Temas: "poc", "revert", "não compensou"

### Alternativas (observável)
Manter a busca no banco (opção que prevaleceu, Slack 2023-06-06 10:32). Nenhuma outra alternativa de busca é citada.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Busca de pacientes sem tolerância a erro de digitação e acento (Slack 2023-05-09 11:00).
- Por que esta abordagem foi escolhida? Para testar busca tolerante a erro; escolhida como teste de duas semanas, não como decisão definitiva.
- Por que foi revertida? "Mais um serviço pra manter (índice, reindexação quando falha, backup, alerta), e pro volume atual a diferença foi pequena" (Slack 2023-06-06 10:31).
- Que alternativas foram consideradas? [NEEDS INPUT: nenhum outro buscador (Elasticsearch, `pg_trgm`, `unaccent`) é citado.]
- [NEEDS INPUT: onde o Meilisearch rodou (produção ou só staging); o compose usava `MEILI_ENV: development` e o Slack só diz "num container do lado do worker".]
- [NEEDS INPUT: números do teste ("trazemos os números") não estão registrados.]

## ADRs Potenciais Relacionados
- relates to: [PostgreSQL como banco relacional](./postgresql-como-banco-relacional.md): a busca de hoje continua no banco. Evidência: Slack 2023-06-06 10:32.
- relates to: busca de pacientes por CPF com hash (módulo TENANT, ainda não analisado), que usa o banco. Evidência: `98ff77d` (2022-05-12).

## Rastros
- `contexto/slack/geral.md`, 2023-05-09 11:00 a 11:12: motivação, proposta, "é teste. duas semanas e a gente decide", "fechado".
- `contexto/slack/geral.md`, 2023-05-24 10:00 e 10:05: índice desatualizado após reinício do Meilisearch.
- `contexto/slack/geral.md`, 2023-06-06 10:30 a 10:35 e 2023-06-07 14:10: resultado do teste, reversão e container desligado.

## Divergências entre Fontes
Nenhuma encontrada. (O commit `a08461f` rotula a mudança "poc", coerente com o Slack.)

## Notas Adicionais
Score 100 é o piso garantido para a categoria 1. Pelas dimensões, o valor honesto seria menor (escopo 5, custo de mudança 5, conhecimento 5, total 90, faixa `consider`). Mantida em `must-document/` porque a regra do Step 0 determina isso; sugiro rever no checkpoint de corte de 8 a 16 ADRs. Os commits de 2023-05-16 vêm 7 dias depois do rastro de 2023-05-09; a data da decisão segue o rastro.
