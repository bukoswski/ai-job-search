# TODO — Cursor runtime + setup Pedro Mendes

## Fase 1 — Cursor como SSOT
- [x] Branch `feature/cursor-agent-ssot`
- [x] `AGENTS.md` aponta para `.cursor/`
- [x] Paths `.claude/` → `.cursor/` em commands/skills
- [x] `.cursor/README.md`

## Fase 2 — Pronto para execução
- [x] Criar `.cursor/commands/scrape.md`
- [x] `/setup` Path A a partir de `documents/` (CV, LinkedIn, diplomas)
- [x] Popular perfil (`CLAUDE.md`, skills 01/02/04/05/07, `search-queries.md`, `cv/main_example.tex`)
- [x] Criar `job_search_tracker.csv` + `job_scraper/seen_jobs.json`

## Fase 3 — Ajuste de busca (2026-07-28)
- [x] Geografias: SP/Guarulhos 1º; remoto PT (Lisboa/Porto); UE/CA/US
- [x] Stack diversificada: Python + .NET/C# + JS/TS (não só Django)
- [x] Portais diversificados em `search-queries.md` (Remotar, Trampos, WWR, RemoteOK, etc.)
- [x] Alinhar CLAUDE.md / 01-profile / 04-evaluation

## Fase 4 — Fora de escopo / follow-ups
- [ ] Confirmar GitHub URL; email secundário
- [ ] Completar stub STAR “dual-role load” em `07-interview-prep.md`
- [ ] Atualizar README.md / SETUP.md / CI (ainda referem Claude Code)
- [ ] Abrir Cursor com pasta raiz `ai-job-search` e correr `/scrape`
- [ ] (Opcional) `/add-portal` para 1–2 boards BR prioritários (ex. Remotar, Trampos)

## Resoluções de conflito (/setup)
1. **Email:** `pedromendes.se01@gmail.com` (CV) — LinkedIn também lista `freitas.mendesph@gmail.com` (não usado como principal)
2. **LinkedIn URL:** `pedro-henrique-mendes-985159235` (export LinkedIn)
3. **Localização:** residência Guarulhos, SP; pesquisa alvo Lisboa e Região (LinkedIn)
4. **CST:** concluído Jul 2026 (histórico oficial) — CV/LinkedIn ainda mostravam fim 2027
5. **Nome profissional:** Pedro Henrique Mendes (CV); legal: Pedro Henrique Mendes de Freitas (diploma)

## Próximo comando
```
/scrape
```
ou `/apply <url-da-vaga>`
