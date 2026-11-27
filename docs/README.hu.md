[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Magyar**

# Hivatalos jogi kutatás az Ön AI asszisztenséhez — Magyarország (`hu-legal-mcp`)

Ez az ingyenes, csak olvasási módú Model Context Protocol (MCP) szerver összeköti az Ön AI alkalmazását (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) a Nemzeti Jogszabálytárral (`njt.hu`) és a Bírósági Határozatok Gyűjteményével (`eakta.birosag.hu`) **Magyarország** vonatkozásában.

**Ingyenes & Nyílt forráskódú (MIT) · Csak olvasás hivatalos portálokról · Nincs API kulcs · Nem érinti a személyes fájlokat · 1 kattintásos eltávolítás**

---

## Egyszerű telepítés (Kódolás és ZIP nélkül)

> [!TIP]
> **1 fájlos telepítő (ZIP kibontás nélkül):** Töltse le az alábbi egyetlen fájlt és kattintson rá duplán — a háttérben automatikusan letölti a szükséges fájlokat a GitHubról és megnyitja a grafikus telepítőt. A teljes ZIP (`<> Code` → `Download ZIP`) opcionálisan továbbra is elérhető.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/hu-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/hu-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Több országra van szüksége? Használja az **[Egységes többországos telepítőt (jurisatlas/cli)](https://github.com/jurisatlas/cli)** vagy a **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)** szervert.

1. **Töltsön le 1 fájlt:** Kattintson a fenti Windows (`.bat`) vagy macOS (`.command`) linkre (vagy opcionálisan a teljes ZIP-re).
2. **Indítás dupla kattintással:** Az indító a háttérben automatikusan letölti a friss fájlokat a GitHubról, és megnyitja a telepítő ablakot.
3. **AI alkalmazások csatlakoztatása:** Ellenőrizze az automatikusan felismert AI programokat (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kattintson a **Install to Selected AI Clients** gombra, majd indítsa újra az AI alkalmazást.

**Megjegyzés ChatGPT Desktop / Web & Claude Web esetén:** Ezek az alkalmazások távoli HTTPS MCP URL-t használnak (`--transport streamable-http`, lásd alább).

### Csatlakozás MCP linkkel vagy JSON-nal

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `hu-legal-mcp` via `https://github.com/jurisatlas/hu-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `hu-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Windows SmartScreen vagy macOS Gatekeeper figyelmeztetést lát? (Normális & Biztonságos)</b></summary>

- **Windows (SmartScreen):** Kattintson a **További információ (More info)** → **Futtatás mindenképpen (Run anyway)** gombra.
- **macOS (Gatekeeper / Sequoia):** Nyissa meg a **Rendszerbeállítások → Adatvédelem és biztonság** menüt, majd kattintson a **Megnyitás mindenképpen (Open Anyway)** gombra.

</details>

**Biztonság & 1 kattintásos eltávolítás:** Kizárólag olvasási módban működik nyilvános hivatalos portálokon, és nem fér hozzá a személyes fájlokhoz. A teljes eltávolításhoz nyissa meg újra a telepítőt és kattintson az **Uninstall / Remove** gombra.

---

## Próbálja ki azonnal: 3 minta prompt

1. > Ellenőrizd a(z) `ECLI:HU:KURI:2024:100 or 2013. évi V. törvény` hivatkozást Magyarország hivatalos nyilvántartásaiban, és foglald össze a lényeget.
2. > Keresd meg a hatályos jogszabályokat és ítélkezési gyakorlatot Magyarország területén egy konkrét jogi kérdésben, hivatalos hivatkozásokkal.
3. > Mutasd be a bírósági szinteket Magyarország rendszerében, és keress friss ítélőtáblai döntéseket.

---

## Bírósági szintek és hivatalos források

| Bírósági szint | Lefedett bíróságok |
|:---|:---|
| **Elsőfok (113 Járásbíróság)** | 113 Járásbíróságok (District Courts across Hungary) |
| **Másodfok (20 Törvényszék és 5 Ítélőtábla)** | 20 Törvényszékek (Regional Courts) & 5 Ítélőtáblák (Regional Courts of Appeal: Budapest, Debrecen, Győr, Pécs, Szeged) |
| **Kúria és Alkotmánybíróság** | Kúria (Supreme Court of Hungary) & Alkotmánybíróság (Constitutional Court) |

- **Nemzeti Jogszabálytár (njt.hu):** [https://njt.hu](https://njt.hu) (`njt.hu`, `net.jogtar.hu`, `magyarkozlony.hu`)
- **Bírósági Határozatok Gyűjteménye BHGY (eakta.birosag.hu — Járásbíróságok, Törvényszékek, Ítélőtáblák & Kúria):** [https://eakta.birosag.hu/anonimizalt-hatarozatok](https://eakta.birosag.hu/anonimizalt-hatarozatok) (`birosag.hu`, `eakta.birosag.hu`, `kuria-birosag.hu`, `alkotmanybirosag.hu`)

---

<details>
<summary><b>Fejlesztői technikai leírás (6 MCP eszköz, 3 prompt, uvx, kézi JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Hungary. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Hungary, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Regional & Appellate Courts (Törvényszékek & Ítélőtáblák), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Hungary. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Hungary citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/hu-legal-mcp/archive/refs/heads/main.zip hu-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/hu-legal-mcp/archive/refs/heads/main.zip hu-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "hu-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/hu-legal-mcp/archive/refs/heads/main.zip",
        "hu-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "hu-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/hu-legal-mcp/archive/refs/heads/main.zip",
        "hu-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Nem minősül jogi tanácsadásnak:** A JurisAtlas kutatástámogató eszköz. A jogszabályokat mindig ellenőrizze a hivatalos közlönyökben. Csak a `VERIFIED_OFFICIAL_RECORD` származik hivatalos API-ból. ([MIT License](../LICENSE))
