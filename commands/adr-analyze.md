---
description: |
    Mapeie o codebase (Fase 1) ou identifique potential ADRs por módulo (Fase 2) com o adr-analyzer. Usage: /adr-analyze [MODULE_ID ...] [--project-dir=<path>] [--context-dir=<path>] [--output-dir=<path>] [--remap]
---

Porta de entrada das **Fases 1 e 2** do fluxo de ADRs. A fase é decidida pelo estado do
disco, não por argumento: sem `mapping.md` é Fase 1; com ele, Fase 2. A Fase 3 é o
`/adr-generate`.

## 1. Parse dos argumentos

- **MODULE_ID** (zero ou mais): ids de módulo como aparecem no `mapping.md` (ex: `CROSS AUTH API`).
- `--project-dir=<path>`: opcional, default `.`. Diretório do código a analisar.
- `--context-dir=<path>`: opcional. Documentação para guiar o mapping (HLD, PRD, FDDs, diagramas). Recomendado: `docs` quando já existir um `docs/HLD.md`.
- `--output-dir=<path>`: opcional, default `docs/adrs`. É o `{OUTPUT_DIR}` de todos os paths abaixo e precisa ser o mesmo depois, no `/adr-generate`.
- `--remap`: refaz a Fase 1 mesmo com `mapping.md` existente.

## 2. Validação: Early Return

Valide **antes** de despachar qualquer agent:

| Situação | O que fazer |
|---|---|
| `--project-dir` não existe ou não tem código-fonte (nenhum manifest de dependências nem pasta de código) | Early Return: "Não encontrei código em `<project-dir>`. O fluxo de ADRs analisa código existente." |
| `--context-dir` informado e inexistente | Early Return citando o path |
| Não é repositório git (`git rev-parse` falha) | **Não aborte.** Avise que os potential ADRs sairão sem datas nem contexto temporal ("Histórico git indisponível") e que o `adr-linker` não vai conseguir detectar substituições. Pergunte se segue |

## 3. Escolha da fase

| Estado | Fase |
|---|---|
| `{OUTPUT_DIR}/mapping.md` não existe | **Fase 1**. Se MODULE_ID foi informado, avise que ele é ignorado nesta rodada: os IDs só existem depois do mapping |
| `mapping.md` existe e `--remap` | **Fase 1 de novo**. Antes, mostre a data do mapping atual e pergunte: sobrescrever, gravar o antigo como `mapping-<AAAA-MM-DD>.md`, ou cancelar. Avise que potential ADRs já criados continuam com os IDs de módulo antigos |
| `mapping.md` existe, sem MODULE_ID | **Nenhuma, ainda.** Leia o Índice de Módulos do `mapping.md` e o `potential-adrs-index.md` (se existir) e mostre a lista de módulos com o estado de cada um (analisado em `<data>` / pendente) e o escopo (Pequeno/Médio/Grande). Sugira começar por `CROSS` se ele estiver pendente e pergunte quais módulos analisar |
| `mapping.md` existe, com MODULE_ID | **Fase 2** |

Na Fase 2, valide cada MODULE_ID contra o Índice de Módulos do `mapping.md`. Algum
inexistente → aborte citando o id pedido e a lista de ids válidos.

## 4. Despacho

Invoque o agent pela Agent tool com `subagent_type="adr-analyzer"`.

**Fase 1**: um único agent.

"Execute a Fase 1 (Codebase Mapping).

Project dir: [PROJECT_DIR]
Context dir: [CONTEXT_DIR ou 'nenhum']
Output dir: [OUTPUT_DIR]

Grave `[OUTPUT_DIR]/mapping.md` seguindo a estrutura do seu prompt, incluindo o módulo `CROSS`. No REPORT: path gravado, lista de módulos (ID, nome, escopo) e divergências entre a documentação de contexto e o código, se houver."

**Fase 2**: **um agent por módulo, em sequência, nunca em paralelo**. A deduplicação de
decisões transversais depende de cada agent enxergar o que o anterior gravou; dois agents
em paralelo criariam o mesmo potential ADR de framework/ORM/banco em `CROSS`. Se `CROSS`
estiver entre os pedidos, rode-o primeiro.

"Execute a Fase 2 (Identificação de Potential ADRs) para o módulo [MODULE_ID].

Output dir: [OUTPUT_DIR]
ADRs dir: [OUTPUT_DIR]/generated/

Antes de criar qualquer arquivo, aplique 'Decisões transversais e deduplicação': decisões do Step 0 vão para `CROSS`, e nada que já exista em `potential-adrs/` (incluindo `done/`) ou em `generated/` é criado de novo. Atualize `[OUTPUT_DIR]/potential-adrs-index.md`.

No REPORT: cada arquivo criado (path, prioridade, score), cada decisão descartada por já existir (e onde existe) e a quantidade de arquivos de código lidos."

Se um módulo passar de ~150 arquivos lidos, o agent avisa (é regra dele). Repasse o aviso
e pergunte se segue para o próximo módulo.

## 5. Relatório

**Fase 1**: path do `mapping.md`, tabela de módulos (ID, nome, escopo), divergências com o
contexto, e o próximo passo:

"Mapping pronto. Próximo passo: `/adr-analyze CROSS` e depois os demais módulos, um ou
dois por vez (ex: `/adr-analyze AUTH API`)."

**Fase 2**, consolidado de todos os módulos da rodada:

| Módulo analisado | must-document | consider | Já existentes (não recriados) |
|---|---|---|---|

Mais: módulos ainda pendentes no mapping e o próximo passo:

"Para gerar os ADRs formais: `/adr-generate` (todos) ou `/adr-generate <MODULE_ID ...>`.
Use o mesmo `--output-dir` desta rodada, se não for o padrão."

## IDIOMA

Prompts, relatório e mensagens ao usuário em português (pt-BR). Ficam literais: os nomes
de pasta (`potential-adrs/`, `must-document/`, `consider/`, `done/`, `generated/`), o
nome de arquivo `mapping.md` e o id de módulo `CROSS`.
