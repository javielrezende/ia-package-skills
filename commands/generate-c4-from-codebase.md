---
description: |
    Gere C4 diagrams do sistema a partir do código do repositório, apoiado em HLD, mapping do adr-analyzer e ADRs (sem FDD). Usage: /generate-c4-from-codebase [output-folder] [--name=<nome>] [--context-dir=<path>] [--container=<id>] [--code-level=<componente>] [--no-images]
---

Gera o C4 do **sistema**, não de uma feature: C1 e C2 do sistema inteiro, um C3 por
container e C4 (código) só sob pedido. A fonte de verdade é o código; os documentos
completam o que o código não mostra (atores, sistemas externos, propósito, motivos).
Para diagramas de **uma feature** a partir de um FDD, o command é `/generate-c4-from-fdd`.

## 1. Parse dos argumentos

- **output-folder** (posicional, opcional): default `docs/c4`.
- `--name=<nome>`: nome base dos arquivos. Default: ver passo 3.
- `--context-dir=<path>`: pasta de documentação. Default: `docs`, se existir.
- `--container=<id>`: gera só o C3 deste container (id do C2 de uma rodada anterior, listado em `<nome>-c4.md`).
- `--code-level=<componente>`: gera o C4 (código) deste componente. Aceita o nome do componente de um C3 anterior ou um path de pasta do código.
- `--no-images`: não gera PNG. Sem a flag, gera.

`--container` e `--code-level` são execuções parciais: não refazem C1, C2 nem os outros C3.

## 2. Validação e levantamento das fontes: Early Return

| Situação | O que fazer |
|---|---|
| Não há código-fonte na raiz (nenhum manifest de dependências nem pasta de código) | Early Return: "Não encontrei código neste repositório. Para diagramas a partir de um documento, use `/generate-c4-from-fdd`." |
| `--context-dir` informado e inexistente | Early Return citando o path |
| `--container` ou `--code-level` sem `<nome>-c4.md` de rodada anterior | Não aborte. Avise que os ids de container e componente só existem depois de uma rodada completa e pergunte se segue mesmo assim (o agent identifica o alvo pelo nome ou path) ou se prefere rodar sem a flag primeiro |

Em seguida, procure as fontes de contexto e anuncie o que encontrou, em uma tabela:

| Fonte | Path procurado | Uso |
|---|---|---|
| HLD | `<context-dir>/HLD.md` (sem ele, o `HLD-<AAAA-MM-DD>.md` mais recente) | Atores, sistemas externos e propósito (C1) |
| Mapping | `<context-dir>/adrs/mapping.md` | Módulos e stack: ponto de partida do C2 e dos C3 |
| ADRs | `<context-dir>/adrs/generated/` | Justificativas em notes |
| Outros | `README*` na raiz e demais `.md` do context dir | Contexto geral |

Fonte ausente não aborta. Diga o impacto em uma linha. Sem HLD: "o C1 vai sair só com o que o código mostra; atores serão marcados como inferidos". Sem mapping: "os containers e componentes serão levantados direto do código". Sugira a ordem do pacote (HLD → `/adr-analyze` → C4) e pergunte se segue agora ou prefere gerar as fontes antes. Se todas existirem, siga sem perguntar.

## 3. Nome base

O primeiro que existir vale:
1. `--name`;
2. o nome do sistema na linha de título do HLD (`### HLD: <nome>`), em minúsculas, sem acento e com hifens;
3. o nome da pasta raiz do repositório.

Anuncie o nome escolhido.

## 4. Conflito com arquivos existentes

Arquivos no alvo desta rodada:
- rodada completa: `<nome>-c1.puml`, `<nome>-c2.puml`, `<nome>-c3-*.puml`, `<nome>-c4-*.puml` (e os `.png` de mesmo nome) e `<nome>-c4.md`;
- `--container=<id>`: só `<nome>-c3-<id>.puml` e o `.png` dele;
- `--code-level=<c>`: só `<nome>-c4-<c>.puml` e o `.png` dele.

Se algum existir, liste-os e pergunte:
- **sobrescrever**: na rodada completa, apague antes o conjunto antigo inteiro, para que um nível ou container que desta vez saia pulado não deixe o diagrama velho no lugar. Na parcial, apague só o arquivo do alvo. O `<nome>-c4.md` de uma rodada parcial é atualizado pelo agent, não apagado;
- **gravar com data** (só na rodada completa): o nome base passa a ser `<nome>-<AAAA-MM-DD>`;
- **cancelar**.

Só prossiga depois da resposta.

## 5. Despacho

Invoque o agent pela Agent tool com `subagent_type="c4-diagram-generator"`, com este prompt:

"Modo: codebase

Gere os C4 diagrams do sistema [NOME_BASE] a partir do código deste repositório.

Output folder: [OUTPUT_FOLDER]
Nome base dos arquivos: [NOME_BASE]
HLD: [path ou 'ausente']
Mapping: [path ou 'ausente']
ADRs: [path ou 'ausente']
Outros documentos de contexto: [lista ou 'nenhum']
[Container: <id>]            ← só com --container
[Code level: <componente>]   ← só com --code-level
Geração de PNG: [PNG_INSTRUCTION]

Siga a seção MODO CODEBASE e depois o workflow completo (Fases 2 a 6).

LEMBRETES CRÍTICOS:
- O código é a fonte de verdade; documentos completam o que o código não mostra. Divergência: o diagram segue o código e a divergência vai para o .md
- Todo elemento e relação tem origem registrada na tabela de Rastreabilidade do .md ([código] arquivo:linha, [doc] arquivo, ou [inferido] com justificativa). Nada de paths nos diagrams
- Ferramentas só de desenvolvimento não entram no C2
- Um C3 por container de código próprio (máx. 4 numa rodada completa); C4 só se 'Code level' estiver no prompt
- Diagrams e .md em pt-BR, termos técnicos em inglês
- [PNG_BEHAVIOR]

O REPORT deve incluir:
- Lista explícita de TODOS os arquivos criados ou atualizados (.puml, .md e .png)
- Containers identificados (id, tecnologia) e para quais houve C3
- Níveis e containers pulados, com o motivo
- Quantidade de elementos [inferido] e de divergências documentação x código
- Resultados da geração de PNG (se aplicável)"

`[PNG_INSTRUCTION]` e `[PNG_BEHAVIOR]`: com `--no-images`, `DISABLED` e "Pule a geração de PNG (Fase 5.6) inteiramente". Sem a flag, `ENABLED` e "Execute a Fase 5.6: gere imagens PNG com correção automática de erros (máx 3 tentativas por arquivo)".

## 6. Conferência e relatório

Antes de relatar, confira no disco que cada arquivo listado pelo agent existe. Arquivo relatado e ausente é falha (o hook de `SubagentStop` também sinaliza).

Relatório ao usuário:
- arquivos gerados, por nível;
- tabela de containers (id, tecnologia, tem C3?);
- pulados e motivos;
- inferências e divergências: quantidade, e onde ver (`<nome>-c4.md`);
- próximos passos: `--container=<id>` para os containers sem C3 e `--code-level=<componente>` para os candidatos listados no `.md`.

Se o PlantUML não estiver instalado, repasse a instrução do agent. Não instale nada: a instalação é decisão do usuário.

## IDIOMA

Mensagens e relatório em pt-BR. Ficam literais: os nomes de arquivo (`<nome>-c1.puml`, `<nome>-c3-<container>.puml`, `<nome>-c4.md`), os ids de container e as marcas `[código]`, `[doc]`, `[inferido]`.
