# Pacote de documentação e arquitetura — extraído do `ia-package`

Estas peças viviam no plugin [`ia-package`](https://github.com/javielrezende/ia-package) e
saíram de lá porque **não participam do fluxo agêntico principal**. Nenhuma skill de
execução daquele plugin (`spec-writer`, `implement-feature`, `evaluator`, `fix-runner`,
`implement-and-evaluate`, `implement-and-evaluate-tmux`) lê o que qualquer uma destas
produz. São ferramentas de invocação avulsa: uma pessoa chama, uma pessoa lê o resultado.

| | |
|---|---|
| Origem | `javielrezende/ia-package`, branch `main` @ `5353d11` |
| Data da extração | 20 set 2026 |
| Conteúdo | 5 skills, 5 commands, 5 agents, 1 hook |
| Estado | **cópia crua.** Não é um plugin instalável ainda — veja "O que falta para rodar" |

---

## Os três sub-fluxos

Eles se conectam entre si (o FDD das entrevistas alimenta os commands de diagrama por FDD;
o HLD e o mapping dos ADRs alimentam o C4 a partir do código), mas cada um tem porta de
entrada própria e pode ser usado sozinho.

### 1. Entrevistas — `skills/for-interviews/`

Uma pergunta por vez, resposta do usuário guiando a próxima. Saída em Markdown (pt-BR),
com export opcional em JSON.

| Skill | Produz | Onde grava |
|---|---|---|
| `generate-prd-for-feature` | PRD de **uma** feature | `docs/F<ID>-<slug>/PRD.md` |
| `generate-high-level-design` | HLD: arquitetura, componentes, fluxos de requisição e dados, modelo de dados, interfaces, escalabilidade, segurança, observabilidade, riscos. Em codebase existente, lê o código primeiro e só entrevista o que o código não responde | `docs/HLD.md` (um por projeto) |
| `generate-feature-design-doc` | FDD: contratos públicos, matriz de erros, observabilidade | `docs/F<ID>-<slug>/FDD.md` |
| `generate-deep-research-part-1` | Briefing de pesquisa (máx. 6 perguntas). Não faz a pesquisa | saída no chat |
| `generate-deep-research-part-2` | Formata o resultado de uma pesquisa em 16 seções, sem resumir | saída no chat |

**Resolução da pasta da feature (PRD de feature e FDD).** Um único match `docs/F<ID>-*/` →
grava lá. Vários matches → pergunta. Nenhum → cai em `docs/PRD-<slug>.md` ou
`docs/FDD-<slug>.md` na raiz de `docs/`, e a skill avisa que fez isso.

**Nada é sobrescrito calado.** Arquivo de destino existente → a skill mostra o que há lá e
oferece sobrescrever, gravar com a data no nome, ou não gravar.

### 2. ADRs — três fases

| Fase | Peça | Produz |
|---|---|---|
| 1 e 2 — mapeamento e identificação | command `/adr-analyze [MODULE_ID ...] [--project-dir=] [--context-dir=] [--output-dir=] [--remap]` → agent `adr-analyzer` | `docs/adrs/mapping.md` (sem mapping: Fase 1), depois `docs/adrs/potential-adrs/{must-document,consider}/<MODULE>/` (Fase 2, um módulo por vez, em sequência). Decisões do sistema inteiro (infra, framework, ORM, protocolo de API) vão para o módulo `CROSS`, uma vez só |
| 3 — geração | command `/adr-generate [MODULE_ID ...] [--output-dir=] [--context-dir=] [--language=]` | ADRs formais em MADR, em `docs/adrs/generated/<MODULE>/` (ou `needs-input/` quando falta decisão de negócio, custo ou compliance para um humano responder) |
| 3 bis — ligação | agent `adr-linker` | links Markdown bidirecionais entre os ADRs existentes |

**Por que a numeração é trabalho do command, não do agent.** O `adr-generator` processa
**exatamente um** arquivo por invocação, então `/adr-generate` despacha um agent por
potential ADR em paralelo (até 8 por lote). Agentes paralelos não conseguem combinar números
entre si: cada um grava o placeholder `ADR-XXX` e o command atribui a sequência no fim, numa
passada serial, continuando de onde os ADRs existentes pararam.

Um potential ADR só vai para `potential-adrs/done/` depois de o ADR formal estar em disco —
por isso re-rodar `/adr-generate` retoma o que falhou sem duplicar o que já passou.

O `adr-linker` **reescreve cabeçalhos de ADRs que já existiam**: o `/adr-generate` oferece
rodá-lo no fim e só roda com o sim explícito.

### 3. Diagramas

| Command | Agent por trás | Produz |
|---|---|---|
| `/generate-c4-from-fdd <fdd.md> [pasta] [--no-images]` | `c4-diagram-generator` (modo fdd) | C4 de **uma feature**: `docs/c4/<nome>-c[1-4].puml` + `<nome>-c4.md`, e os PNG por default |
| `/generate-c4-from-codebase [pasta] [--name=] [--context-dir=] [--container=<id>] [--code-level=<componente>] [--no-images]` | `c4-diagram-generator` (modo codebase) | C4 do **sistema**, a partir do código: `docs/c4/<nome>-c1.puml`, `<nome>-c2.puml`, um `<nome>-c3-<container>.puml` por container, `<nome>-c4-<componente>.puml` só sob pedido, e `<nome>-c4.md` com a rastreabilidade de cada elemento |
| `/generate-mermaid-diagram-from-fdd <fdd.md> [pasta]` | `mermaid-diagram-generator` | `docs/mermaid/<nome>-diagrams.md` |

**O nome base sai da feature, não do arquivo do FDD.** `docs/F03-video-upload/FDD.md` (ou
`FDD-<AAAA-MM-DD>.md` na mesma pasta) → `F03-video-upload`; `docs/FDD-upload-de-video.md` →
`upload-de-video`. Um `FDD-<AAAA-MM-DD>.md` na raiz de `docs/` não diz de qual feature é, e
o command pergunta o nome. Se os diagramas daquele nome já existirem, ele pergunta antes de
sobrescrever.

**C4 a partir do código.** Para projeto sem FDD. O código é a fonte de verdade; o HLD dá
atores, sistemas externos e propósito (C1), o `docs/adrs/mapping.md` dá o ponto de partida
dos containers e componentes, e os ADRs justificam escolhas nas notes. Nenhuma dessas
fontes é obrigatória, mas a ordem que rende mais é **HLD → `/adr-analyze` → C4**. O nome
base vem de `--name`, do título do HLD ou da pasta do repositório.

### Hook — `hooks/hooks.json`

Um único hook, do tipo `prompt`, no evento `SubagentStop`: confere pela mensagem final se um
dos 5 agents acima relatou ter gravado os artefatos que prometeu, com o caminho de cada um.
Responde só JSON e só reclama quando tem certeza.

> O texto do prompt ainda descreve o pipeline antigo inteiro
> (`PRD -> HLD -> FDD -> spec/plan -> ADRs -> diagramas`). Está verbatim de propósito — é
> cópia fiel. Ajuste a frase quando definir o escopo do pacote de destino.

---

## O que falta para rodar

A cópia é crua: `skills/`, `commands/`, `agents/` e `hooks/` na mesma hierarquia de origem,
sem manifests. Para o Claude Code descobrir isto como plugin, o repositório de destino
precisa de:

1. **`.claude-plugin/plugin.json`** com, no mínimo, `name`, `version`, `description` e:

   ```json
   "skills": ["./skills/for-interviews/"]
   ```

   🔴 **Esse array é obrigatório.** `skills/` aceita subpastas, mas **só se o caminho estiver
   declarado ali**. Sem a linha, as 5 entrevistas não são descobertas — e o plugin carrega
   sem erro nenhum, em silêncio.

2. **`agents/` na raiz do plugin.** O diretório **não** é varrido recursivamente: um agent em
   `agents/adr/x.md` é silenciosamente ignorado. Os 5 arquivos ficam onde estão.

3. **O bloco `SubagentStop`** de `hooks/hooks.json` incorporado ao `hooks.json` do plugin de
   destino (ou o arquivo inteiro, se o pacote for autônomo).

4. **`.claude-plugin/marketplace.json`**, se for distribuído por marketplace.

Depois de montar, confira o que foi de fato descoberto — a contagem é o único jeito de pegar
uma subpasta não declarada:

```bash
claude plugin validate .
claude plugin details <nome>@<fonte>   # esperado: 5 skills, 5 commands, 5 agents, 1 hook
```

## O que ficou no `ia-package` de propósito

Decisão da extração: o pacote leva só o que é exclusivamente dele. Três peças que serviam aos
dois lados ficaram lá, e vale saber o que se perde:

| Peça | O que se perde aqui |
|---|---|
| hook `PostToolUse` → `flag-open-gaps.sh` | Os `[NEEDS INPUT]`, `TBD` e `<preencher>` que as entrevistas e o `adr-generator` deixam **de propósito** param de ser sinalizados quando um documento é gravado. O risco é o documento ser dado como pronto com os marcadores ainda lá |
| hook `SessionStart` → `pipeline-status.sh` | HLD, FDD, ADRs, C4 e Mermaid deixam de ser anunciados na abertura da sessão. O Claude passa a descobrir que já existe um `docs/HLD.md` só depois de procurar |
| `templates/CLAUDE.example.md` | O projeto de destino precisa do próprio `CLAUDE.md`, com a tabela de onde cada artefato mora. É o que faz as skills gerarem documento aderente ao projeto em vez de genérico |

Os dois hooks são bash + python3, sem dependência externa, e saem em silêncio se `python3`
faltar. Portá-los é copiar dois arquivos e uma entrada de `hooks.json`.

## Duas referências penduradas

Ambas apontam para peças que ficaram no `ia-package`. Nenhuma quebra nada — são frases que
explicam o porquê de uma regra —, mas ficam sem contexto aqui:

| Onde | O que diz | Sugestão |
|---|---|---|
| `skills/for-interviews/generate-prd-for-feature/SKILL.md:576` | Que `docs/PRD.md` pertence ao `prd-writer-for-complete-project` e sobrescrevê-lo apagaria o documento que o resto do pipeline usa como fonte de escopo | Trocar por: "`docs/PRD.md` é o PRD do produto inteiro. Esta skill nunca escreve nesse path" — a regra é a mesma sem citar a skill ausente |
| `skills/for-interviews/generate-feature-design-doc/SKILL.md:58` | Que a pasta da feature é "onde já moram `spec.md`, `plan.md` e `contract.md`" | Trocar por: "a convenção `docs/F<ID>-<slug>/`" — o match é por nome de pasta, não pela presença do trio, então a regra funciona igual |

## Regra de idioma

Os documentos gerados e as mensagens de chat são **pt-BR**. O que não se traduz é o inglês
que carrega peso: texto que outra peça vai procurar. Nestas skills, isso é:

- **Os títulos de seção dos documentos** — as 16 seções do Deep Research Document, as seções
  do HLD e do FDD. São âncoras de estrutura.
- **O placeholder `ADR-XXX`** e os nomes de estado do fluxo de ADRs (`must-document`,
  `consider`, `done`, `needs-input`) — o `/adr-generate` faz parse deles.
- **`[NEEDS INPUT]`** — marcador deixado de propósito, procurado por hook.
- **Os nomes de arquivo** — `<nome>-c[1-4].puml`, `<nome>-c3-<container>.puml`,
  `<nome>-c4-<componente>.puml`, `<nome>-c4.md`, `<nome>-diagrams.md`, `mapping.md`.

Tudo que só é impresso para uma pessoa ler — perguntas da entrevista, avisos, aborts — é
pt-BR. Ninguém faz parse dessas strings.

## Checklist de instalação no destino

- [ ] Copiar `skills/`, `commands/`, `agents/` e `hooks/` preservando a hierarquia
- [ ] Criar `.claude-plugin/plugin.json` **com o array `skills`** apontando para `./skills/for-interviews/`
- [ ] Incorporar o bloco `SubagentStop` ao `hooks.json` do destino
- [ ] Decidir sobre os dois hooks que ficaram para trás (`flag-open-gaps.sh`, `pipeline-status.sh`)
- [ ] Criar o `CLAUDE.md` de exemplo com a tabela de paths dos artefatos
- [ ] Corrigir as duas referências penduradas
- [ ] `claude plugin validate .` e conferir a contagem: **5 skills, 5 commands, 5 agents, 1 hook**
