# `.cursor/` — Agentes, skills e comandos deste projeto

Esta pasta é a **configuração Cursor** do workspace `ai-job-search`. É a fonte da verdade (SSOT) para o runtime do agente neste projeto.

## Conteúdo

| Pasta | Função |
|---|---|
| `agents/` | Subagentes Cursor (ex.: `gemini-research-expert`) |
| `skills/` | Skills do workflow (candidatura, scraper, upskill) |
| `commands/` | Comandos slash (`/setup`, `/apply`, `/rank`, `/interview`, …) |
| `settings.json` | Definições locais do Cursor neste projeto |

## Relação com outras pastas

- **`.agents/skills/`** — CLIs de portais de emprego no formato portátil Agent Skills (não confundir com `.cursor/skills/`).
- **`CLAUDE.md`** — perfil do candidato e overview do workspace (nome histórico do ficheiro; o runtime do agente é Cursor).
- **`AGENTS.md`** — ponteiros canónicos para todos os runtimes de agentes.

Não dupliques regras aqui e noutro sítio: edita sempre os ficheiros sob `.cursor/` quando mudares o comportamento do agente neste projeto.

## Como executar

1. Abre o Cursor com a pasta **`ai-job-search`** como raiz do workspace (não a pasta pai).
2. `/setup` — perfil (já corrido para Pedro Mendes; re-corre se adicionares documentos).
3. `/scrape` — busca vagas (requer `bun` + CLIs em `.agents/skills/`).
4. `/apply <url>` — candidatura (CV + carta).

No Antigravity, as skills de portal em `.agents/skills/` descobrem-se automaticamente; o workflow `/apply` fica no Cursor.
