# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch (prova de conceito rejeitada)
**Status:** Rejected
**Data:** 2023-05-09
**relates to:** [ADR-004: PostgreSQL como banco relacional](ADR-004-postgresql-como-banco-relacional.md)

## Contexto e Problema

Em 2023-05-09, clínicas grandes reclamaram da busca de pacientes: nomes digitados com erro ou sem acento não eram encontrados. A busca ocorria direto no banco relacional. Marcos Teixeira e Thiago Fonseca propuseram testar Laravel Scout com Meilisearch, um buscador tolerante a erros de digitação.

Rafael Lima aprovou a proposta explicitamente como teste temporário: "é teste. duas semanas e a gente decide". A decisão registrada, portanto, foi a de experimentar, não a de adotar a tecnologia em definitivo.

As fontes indicam uso com dados reais de clínica: em 2023-05-18 "a busca por nome do painel tá usando o Scout" (Marcos), em 2023-05-24 o índice da Serra Azul ficou desatualizado e "paciente novo não aparecia na busca" (Juliana), e o container foi desligado em 2023-06-07 (Thiago). Só o compose de desenvolvimento usa `MEILI_ENV: development`. **Needs Input:** confirmação formal de que o teste rodou em produção; nenhuma fonte usa a palavra.

## Opções Consideradas

1. Laravel Scout com Meilisearch como serviço adicional de busca (a proposta testada).
2. Manter a busca no banco relacional (opção que prevaleceu ao fim do teste).

**Needs Input:** quais outras alternativas foram consideradas? Nenhuma fonte cita outro buscador nem melhorias na busca do banco além da sugestão de "melhorar o filtro por nome".

## Decisão

Foi aprovado um teste de duas semanas com Scout e Meilisearch. Entre 2023-05-16 e 2023-05-18 a prova de conceito foi implementada em três commits: integração do Scout no modelo de paciente, serviço do Meilisearch no compose e indexação usada pela listagem de pacientes.

Em 2023-06-06 Marcos concluiu "não compensou" e a equipe decidiu não adotar a tecnologia. Os motivos registrados: "é mais um serviço pra manter (índice, reindexação quando falha, backup, alerta), e pro volume atual a diferença foi pequena" (Marcos, 10:31) e "a maior clínica tem uns 30 mil pacientes. a busca de hoje no banco dá conta, e se precisar dá pra melhorar o filtro por nome" (Thiago, 10:32). Rafael aprovou a reversão ("era pra isso que servia o teste"). Os três commits foram revertidos no mesmo dia e o container foi desligado em 2023-06-07. A busca continua no banco.

**Por que o Status é Rejected:** a abordagem nunca foi aceita como decisão definitiva (era um teste), então não é Deprecated. Também não há decisão substituta registrada, já que a busca permaneceu no banco, então não é Superseded. A proposta foi avaliada e recusada ao fim do teste.

## Consequências

### Positivas

- O sistema deixou de operar um serviço adicional (índice, reindexação, backup e alerta), motivo citado por Marcos em 2023-06-06.
- A busca de pacientes segue num único armazenamento, sem risco de índice divergente do banco.

### Negativas

- A busca continua sem tolerância a erro de digitação e acento, problema que motivou o teste. Thiago sugeriu "melhorar o filtro por nome" no banco caso a necessidade cresça.
- Em 2023-05-24 o índice de uma clínica grande ficou desatualizado após um reinício do Meilisearch ("as atualizações daquela hora se perderam"), o que reforçou o custo operacional.

**Needs Input:** quais números do teste ("trazemos os números") sustentaram a conclusão de que a diferença foi pequena para o volume atual? Não estão registrados.

## Divergências entre Fontes

Nenhuma encontrada. Os commits rotulam a mudança como "poc", coerente com o Slack. A implementação (2023-05-16) vem sete dias depois da aprovação (2023-05-09); a data da decisão segue o Slack, que registra a aprovação.

## Evidências

### Commits

- `a08461f` 2023-05-16 feat: busca de pacientes com scout (poc)
- `0494bd3` 2023-05-16 chore: meilisearch no compose
- `8629f57` 2023-05-18 feat: indexa pacientes no meilisearch
- `a9de541` 2023-06-06 Revert "feat: indexa pacientes no meilisearch"
- `307e564` 2023-06-06 Revert "chore: meilisearch no compose"
- `c99efbb` 2023-06-06 Revert "feat: busca de pacientes com scout (poc)"

### Arquivos

- `config/scout.php` (criado em `a08461f`, removido em `c99efbb`)
- `docker-compose.yml` (serviço adicionado em `0494bd3`, removido em `307e564`)
- `app/Models/Paciente.php`
- `app/Http/Controllers/PacienteController.php`
- `.env.example`

### Rastros

- `contexto/slack/geral.md`, 2023-05-09 11:00 a 11:12: motivação, proposta e aprovação como teste.
- `contexto/slack/geral.md`, 2023-05-24 10:00 e 10:05: índice desatualizado após reinício.
- `contexto/slack/geral.md`, 2023-06-06 10:30 a 10:35 e 2023-06-07 14:10: resultado do teste, reversão e container desligado.
