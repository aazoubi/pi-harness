# pi-harness

Meine persönliche [pi](https://github.com/earendil-works/pi) Coding-Agent Konfiguration:
Settings, Extensions, Sub-Agents, Prompt-Templates und Themes — zum schnellen
Wiederherstellen auf einem neuen Rechner.

`pi` selbst ist **nicht** Teil dieses Repos, sondern wird als npm-Package installiert.

## Voraussetzungen

- Node.js (>= 20 empfohlen)
- `pi` als npm-Package installiert:

```bash
npm install -g @earendil-works/pi-coding-agent
```

## Installation

```bash
git clone https://github.com/aazoubi/pi-harness.git
cd pi-harness
./install.sh
```

Das Script kopiert die Konfiguration nach `~/.pi/agent/` (Pfad überschreibbar via
`PI_DIR=/pfad ./install.sh`). Existierende Dateien/Ordner werden vorher als
`*.bak.<timestamp>` gesichert, nichts wird stillschweigend überschrieben.

Danach einmalig einloggen (Auth-Daten sind bewusst **nicht** im Repo):

```bash
pi auth
```

## Inhalt

| Pfad | Zweck |
|---|---|
| `settings.json` | globale pi-Settings (Theme, Default-Provider/Model, installierte Packages) |
| `mcp.json` | MCP-Server-Konfiguration (z. B. Playwright) |
| `models-store.json` | zusätzliche/benutzerdefinierte Modell-Definitionen |
| `agents/` | Sub-Agent-Definitionen (planner, reviewer, scout, worker) |
| `extensions/` | eigene pi-Extensions (Memory, Side-Chat, Subagents-UI, Workflow-Runner, Firecrawl, Fast-Mode, Code-State, Tool-Display, RTK-Plugin, Tiles …) |
| `prompts/` | wiederverwendbare Prompt-Templates (Workflow: implement, scout-and-plan; Skill-Befehle: spec, plan, build, test, review, code-simplify) |
| `themes/` | eigenes Terminal-Theme (Catppuccin Mocha) |

## Synchron halten (`sync.sh`)

```bash
./sync.sh status         # Unterschiede zwischen Repo und ~/.pi/agent (nur Allowlist)
./sync.sh push           # Vorschau: was wuerde ins Repo uebernommen
./sync.sh push --yes     # committen und pushen (ohne den aktiven gh-Account umzuschalten)
./sync.sh pull           # nur fehlende Dateien aus dem Repo holen, nie etwas ueberschreiben
```

Synchronisiert wird nur eine feste Allowlist (Prompts, Themes, Agents, `tiles.ts`, `models-store.json`). `settings.json`,
Zugangsdaten und Sessions werden nie angefasst. Vor jedem Push prueft ein Scan auf Firmen-/Arbeitsbezug; die Begriffe stehen in
`.sync.local` (nicht im Git, Vorlage: `.sync.local.example`). Ohne diese Datei wird nichts gepusht.

## Hinweise

- Dieses Repo ist **privat** und enthält keine Secrets/API-Keys. `auth.json` und
  Session-/Memory-Verlauf sind bewusst ausgeschlossen.
- Manche Extensions haben eigene `package.json`/Dependencies (z. B. `extensions/workflow`);
  dort ggf. `npm install` im jeweiligen Ordner ausführen.
- **Nur Privates:** Arbeits- und Firmenbezogenes (z. B. Firmen-Pakete in `settings.json`) gehoert nicht in dieses Repo und wird nicht synchronisiert. `settings.json` hier ist bewusst die private Variante.
- Nach dem Sync: pi neu starten, damit Settings/Extensions geladen werden.

<!-- profile:begin (automatisch gepflegt von profile-sync, nicht von Hand ändern) -->
---

Built by [Ahmad Al Zoubi](https://profile.zoubicloud.com) · Platform, backend and cloud developer · [LinkedIn](https://linkedin.com/in/ahmad-al-zoubi-ai) · [GitHub](https://github.com/aazoubi)
<!-- profile:end -->
