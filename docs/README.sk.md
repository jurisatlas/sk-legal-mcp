[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Slovenčina**

# Oficiálna právna rešerš pre vášho AI asistenta — Slovensko (`sk-legal-mcp`)

Tento bezplatný Model Context Protocol (MCP) server v režime len na čítanie prepája vašu AI aplikáciu (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) s portálom Slov-Lex (`slov-lex.sk`) a databázou súdnych rozhodnutí pre **Slovensko** (`obcan.justice.sk`).

**Zadarmo & Open Source (MIT) · Len na čítanie z oficiálnych portálov · Bez API kľúčov · Nedotýka sa osobných súborov · Odinštalácia 1 kliknutím**

---

## Jednoduchá inštalácia (Bez programovania, bez ZIP)

> [!TIP]
> **Inštalátor v 1 súbore (Bez rozbaľovania ZIP):** Stiahnite len jeden súbor nižšie a dvakrát kliknite — automaticky stiahne všetky potrebné súbory z GitHubu na pozadí a otvorí grafického sprievodcu. Celý ZIP (`<> Code` → `Download ZIP`) zostáva voliteľne k dispozícii.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/sk-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/sk-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Potrebujete viac krajín? Použite **[Jednotný inštalátor pre viac krajín (jurisatlas/cli)](https://github.com/jurisatlas/cli)** alebo **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Stiahnite 1 súbor:** Kliknite na odkaz Windows (`.bat`) alebo macOS (`.command`) vyššie (alebo voliteľne celý ZIP).
2. **Dvakrát kliknite na spustenie:** Spúšťač automaticky stiahne potrebné súbory z GitHubu na pozadí a otvorí sprievodcu.
3. **Pripojenie AI aplikácií:** Skontrolujte automaticky rozpoznané AI programy (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kliknite na **Install to Selected AI Clients** a reštartujte AI aplikáciu.

**Poznámka pre ChatGPT Desktop / Web & Claude Web:** Tieto aplikácie používajú vzdialenú HTTPS MCP URL (`--transport streamable-http`, pozri nižšie).

### Pripojenie cez MCP odkaz alebo JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `sk-legal-mcp` via `https://github.com/jurisatlas/sk-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `sk-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Zobrazilo sa upozornenie Windows SmartScreen alebo macOS Gatekeeper? (Normálne a bezpečné)</b></summary>

- **Windows (SmartScreen):** Kliknite na **Ďalšie informácie** → **Napriek tomu spustiť**.
- **macOS (Gatekeeper / Sequoia):** Otvorte **Systémové nastavenia → Súkromie a bezpečnosť** a kliknite na **Napriek tomu otvoriť**.

</details>

**Bezpečnosť & odinštalácia 1 kliknutím:** Pracuje výlučne v režime čítania z verejných oficiálnych zdrojov a nepristupuje k osobným súborom. Pre odstránenie otvorte inštalátor znova a kliknite na **Uninstall / Remove**.

---

## Vyskúšajte hneď: 3 ukážkové prompty

1. > Over citáciu `ECLI:SK:NSSR:2024:1023200123.1 or 40/1964 Z. z.` v oficiálnych registroch pre Slovensko a zhrň kľúčovú právnu vetu.
2. > Vyhľadaj platnú legislatívu a judikatúru pre Slovensko ku konkrétnej právnej otázke s oficiálnymi odkazmi.
3. > Opíš sústavu súdov pre Slovensko a nájdi novšie rozhodnutia krajských súdov.

---

## Sústava súdov a oficiálne zdroje

| Súdna inštancia | Zahrnuté súdy |
|:---|:---|
| **1. stupeň (Okresné, mestské a správne súdy)** | Okresné súdy (District Courts), Mestské súdy (Bratislava & Košice) & Správne súdy (Bratislava, Banská Bystrica, Košice) |
| **2. stupeň (8 Krajských súdov a Špecializovaný trestný súd)** | 8 Krajských súdov (Regional Courts: Bratislava, Trnava, Trenčín, Nitra, Žilina, Banská Bystrica, Prešov, Košice) & Špecializovaný trestný súd |
| **Najvyšší súd SR, NSS SR a Ústavný súd SR** | Najvyšší súd SR (NSSR), Najvyšší správny súd SR (NSS SR) & Ústavný súd SR |

- **Slov-Lex Legal and Information Portal (slov-lex.sk):** [https://www.slov-lex.sk](https://www.slov-lex.sk) (`slov-lex.sk`, `zakonypreludi.sk`, `nrsr.sk`)
- **Otvorené súdy / Ministerstvo spravodlivosti SR - Rozhodnutia všetkých súdov (obcan.justice.sk):** [https://obcan.justice.sk/infosud/-/infosud/zoznam/rozhodnutie](https://obcan.justice.sk/infosud/-/infosud/zoznam/rozhodnutie) (`justice.gov.sk`, `obcan.justice.sk`, `nsud.sk`, `ustavnysud.sk`, `nssud.sk`)

---

<details>
<summary><b>Technická referencia pre vývojárov (6 nástrojov MCP, 3 prompty, uvx, ručný JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Slovakia. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Slovakia, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Regional Courts (Krajské súdy), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Slovakia. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Slovakia citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/sk-legal-mcp/archive/refs/heads/main.zip sk-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/sk-legal-mcp/archive/refs/heads/main.zip sk-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "sk-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/sk-legal-mcp/archive/refs/heads/main.zip",
        "sk-legal-mcp"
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
    "sk-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/sk-legal-mcp/archive/refs/heads/main.zip",
        "sk-legal-mcp"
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

> **Nie je to právne poradenstvo:** JurisAtlas je rešeršný nástroj. Texty vždy overujte na Slov-Lex a v oficiálnych zbierkach. Len `VERIFIED_OFFICIAL_RECORD` pochádza z oficiálneho API. ([MIT License](../LICENSE))
