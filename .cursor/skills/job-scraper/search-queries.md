# Search Queries for Job Scraper

<!-- Updated 2026-07-28: SP/Guarulhos first; remote PT/EU/CA/US; stack diversified; multi-portal -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Shipped country-agnostic CLIs include `linkedin-search` and `freehire-search`; Danish demos and any skill you add with `/add-portal` are included the same way. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Market note (priority order):**
1. **São Paulo / Guarulhos** — presencial, híbrido ou remoto
2. **Portugal remoto** — Lisboa, Porto e região
3. **Remoto internacional** — UE, Canadá, EUA (e boards remote-first)

Danish portal demos (Jobindex, Jobbank, Jobdanmark, Jobnet) are **low priority** unless the user asks.

**Stack note:** Diversify across **Python/Django**, **.NET/C#**, and **JS/TS** (Node, React, Next, Nest, Angular). Do **not** over-weight Django/Python-only queries.

---

## Search Sites

### Tier A — CLIs instalados
- **linkedin.com/jobs** — `linkedin-search` CLI  
  Locations to pass: `São Paulo, Brazil`, `Guarulhos, Brazil`, `Lisbon, Portugal`, `Porto, Portugal`, `Remote`, `Canada`, `United States`
- **freehire** — `freehire-search` CLI where applicable

### Tier B — Brasil (local + remote BR)
- **remotar.com.br** — remote BR
- **trampos.co** — BR
- **revelo.com.br** / **revelo.com** — LatAm / BR tech
- **impulso.network** / Impulso — BR remote
- **nerdin.com.br** — BR
- **programathor.com.br** — BR
- **hipsters.jobs** — BR tech
- **gupy.io** / company boards (via WebSearch when relevant)

### Tier C — Remote global / engineering networks
- **weworkremotely.com**
- **remoteok.com**
- **remote.co** (remote-jobs/developer)
- **workingnomads.com**
- **remoteweekly.ai**
- **devconn.io**
- **terminal.io** (engineers)
- **x-team.com**
- **toptal.com**
- **turing.com**
- **bairesdev.com**
- **upwork.com** (find-work / jobs — contract; flag as freelance channel)
- **flexjobs.com**
- **eurojobs.com**
- **angel.co** / Wellfound (jobs)
- **stackoverflow.com/jobs** (or companies hiring pages)
- **fridayglee.com** (if live)

### Tier D — Curated lists (mine for company careers, not as job boards)
- **github.com/remoteintech/remote-jobs**
- **github.com/lukasz-madon/awesome-remote-job**
- **github.com/lerrua/remote-jobs-brazil**

### Secondary
- Direct Google `site:` searches for known target company career pages

---

## Query Categories

Rotate stacks so each scrape run mixes **Python**, **.NET/C#**, and **JS/TS**. Combine with location terms below.

**Location tokens (use in order of priority):**
- SP/Guarulhos: `São Paulo`, `Guarulhos`, `SP`, `remoto Brasil`, `híbrido São Paulo`
- PT: `Lisboa`, `Lisbon`, `Porto`, `Portugal`, `remoto Portugal`
- Intl remote: `Remote`, `EU remote`, `Canada remote`, `United States remote`, `LATAM remote`

### Priority 1: São Paulo / Guarulhos (presencial | híbrido | remoto)

Strongest geographic priority — home market.

```
site:linkedin.com/jobs "Full Stack" OR "Software Engineer" "São Paulo" OR Guarulhos
site:linkedin.com/jobs (Python OR Django OR ".NET" OR "C#" OR "Node.js" OR React) "São Paulo"
site:remotar.com.br (Python OR ".NET" OR Node OR React) desenvolvedor
site:trampos.co "desenvolvedor" (Python OR ".NET" OR JavaScript OR React)
site:programathor.com.br (Python OR ".NET" OR Node OR React)
site:nerdin.com.br "desenvolvedor" (full stack OR backend OR frontend)
site:revelo.com.br OR site:revelo.com desenvolvedor remoto
site:hipsters.jobs (engenheiro OR desenvolvedor)
"Desenvolvedor Full Stack" OR "Engenheiro de Software" (Python OR ".NET" OR Node) "São Paulo" OR Guarulhos OR remoto
"Desenvolvedor .NET" OR "Desenvolvedor C#" "São Paulo" OR híbrido
"Desenvolvedor Node" OR "React" OR TypeScript "São Paulo" OR remoto Brasil
```

### Priority 2: Stack diversificada — Full Stack / Backend / Frontend

Do not favor only Django. Cover the three proficiency pillars equally.

```
site:linkedin.com/jobs "Software Engineer" (Python OR Django) ("São Paulo" OR Remote OR Portugal OR Canada OR "United States")
site:linkedin.com/jobs (".NET" OR "C#" OR "ASP.NET") ("São Paulo" OR Remote OR Portugal OR Lisbon OR Porto)
site:linkedin.com/jobs ("Node.js" OR TypeScript OR React OR "Next.js" OR Nest) ("São Paulo" OR Remote OR Portugal OR Canada OR "United States")
site:weworkremotely.com (python OR django OR ".net" OR csharp OR "node.js" OR react)
site:remoteok.com (python OR django OR "c#" OR ".net" OR javascript OR typescript OR react OR node)
site:workingnomads.com (python OR ".net" OR node OR react) remote
site:remote.co/remote-jobs/developer (python OR ".net" OR javascript)
site:devconn.io (python OR ".net" OR node OR react)
site:remoteweekly.ai (engineer OR developer) (python OR ".net" OR javascript)
"Full Stack Developer" (Python OR ".NET" OR "Node.js") remote (Brazil OR Portugal OR Canada OR USA OR Europe)
"Backend Engineer" (Django OR ".NET" OR Nest OR Express) remote
"Frontend Engineer" (React OR TypeScript OR Angular) ("São Paulo" OR remote OR Lisbon OR Porto)
```

### Priority 3: Portugal remoto (Lisboa, Porto e região) + UE

```
site:linkedin.com/jobs "Software Engineer" (Python OR ".NET" OR "Node.js" OR React) (Lisbon OR Lisboa OR Porto OR Portugal)
site:linkedin.com/jobs "Full Stack" (Lisbon OR Porto OR Portugal) remote OR hybrid
site:eurojobs.com (developer OR engineer) (Portugal OR Lisbon OR Porto)
"Software Engineer" OR "Full Stack" remote Portugal OR Lisbon OR Porto (Python OR ".NET" OR TypeScript)
"Engenheiro de Software" OR "Programador" remoto Lisboa OR Porto
site:weworkremotely.com OR site:remoteok.com Portugal OR Lisbon OR Europe (python OR ".net" OR node)
```

### Priority 4: Remoto Canadá / EUA / networks (Toptal, Turing, X-Team, etc.)

```
site:linkedin.com/jobs "Software Engineer" Remote (Canada OR "United States") (Python OR ".NET" OR "Node.js" OR React)
site:weworkremotely.com programming
site:remoteok.com remote engineer
site:workingnomads.com remote-development-jobs
site:toptal.com OR site:turing.com OR site:x-team.com OR site:bairesdev.com OR site:terminal.io engineer OR developer
site:angel.co/jobs OR site:wellfound.com (software engineer) remote
site:flexjobs.com remote (developer OR ".net" OR python OR javascript)
site:upwork.com (python OR ".net" OR react OR node) developer
"Software Engineer" remote (Canada OR "United States" OR "Latin America") (Python OR ".NET" OR TypeScript)
```

### Priority 5: Tech Lead / Software Architect (todas as geos)

```
site:linkedin.com/jobs ("Tech Lead" OR "Technical Lead" OR "Software Architect") ("São Paulo" OR Guarulhos OR Lisbon OR Porto OR Remote)
site:linkedin.com/jobs ("Tech Lead" OR Architect) (Python OR ".NET" OR Node OR React)
"líder técnico" OR "arquiteto de software" "São Paulo" OR remoto
site:weworkremotely.com OR site:remoteok.com ("tech lead" OR architect)
```

---

## Location Filter

When evaluating results, classify against:

- **Ideal:** São Paulo / Guarulhos — presencial, híbrido ou remoto; remoto BR com overlap horário SP
- **Strong:** Remoto Portugal (Lisboa, Porto e região); híbrido PT se relocation for realista
- **Acceptable:** Remoto UE / Canadá / EUA (timezone-friendly or async-ok); networks (Toptal, Turing, X-Team, BairesDev, Terminal) se o role for employee/contract claro
- **Borderline:** Presencial fora de SP/Guarulhos no Brasil (ex. só Rio/Curitiba) sem remote; freelance puro no Upwork se o candidato quiser só CLT/PJ emprego
- **Too far / skip:** Presencial obrigatório fora de SP-Guarulhos e fora de PT sem suporte a relocação; Danish-only local boards; roles que exigem cidadania UE/US/CA sem sponsorship e sem path claro

**Workplace types to include:** presencial (SP/Guarulhos only), híbrido, remoto.

---

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

---

## Scrape run balance (obrigatório)

Em cada `/scrape` (modo default = top 3 priorities):

1. Correr queries de **Priority 1** (SP/Guarulhos) primeiro.
2. Misturar stacks: pelo menos uma query **Python**, uma **.NET/C#**, uma **JS/TS** por corrida.
3. Cobrir pelo menos **3 sites Tier B/C** via WebSearch/`site:` além dos CLIs LinkedIn/Freehire.
4. Se o user disser `broad`, correr Priorities 1–5 e mais portais da lista Tier B–D.

## Adapting Queries

- `/scrape` ou `/scrape sp` → Priority 1 (+ balance de stacks)
- `/scrape backend` → backend across Python / .NET / Node
- `/scrape dotnet` ou `/scrape .net` → .NET/C# weighted
- `/scrape js` ou `/scrape node` ou `/scrape react` → JS/TS weighted
- `/scrape portugal` ou `/scrape lisboa` → Priority 3
- `/scrape remote` ou `/scrape canada` ou `/scrape usa` → Priority 4
- `/scrape architect` → Priority 5
- `/scrape broad` → all categories + more portals
