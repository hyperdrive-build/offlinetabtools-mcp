# OfflineTabTools MCP — Zero-Upload Utilities & Deterministic Calculators

Official [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server for **[OfflineTabTools](https://offlinetabtools.com/)** — 42 zero-upload browser utilities (PDF merge/redactor/compressor, bank statement CSV cleaner, EXIF scrubber, AES-256 vault, SRT cleaner, Schedule C tax & mileage calculators) built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Suite:** [offlinetabtools.com](https://offlinetabtools.com/)
- **Popular Zero-Upload PDF Tools:** [Compress PDF Under 2 MB Offline](https://offlinetabtools.com/tools/compress-pdf-under-2mb-offline) · [Sign PDF Offline](https://offlinetabtools.com/tools/sign-pdf-offline)
- **Zero-Upload Architecture Proof:** [offlinetabtools.com/zero-upload-proof](https://offlinetabtools.com/zero-upload-proof)
- **Streamable HTTP MCP Endpoint:** `https://offlinetabtools.com/mcp`
- **Smallpdf & Acrobat Alternatives:** [Smallpdf Alternatives](https://offlinetabtools.com/alternatives/smallpdf) · [Adobe Acrobat Alternatives](https://offlinetabtools.com/alternatives/adobe-acrobat-online) · [iLovePDF Alternatives](https://offlinetabtools.com/alternatives/ilovepdf)

## Quick Connect (Zero Install, No Auth Required)

### Claude Code
```bash
claude mcp add --transport http offlinetabtools https://offlinetabtools.com/mcp
```

### Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "offlinetabtools": {
      "url": "https://offlinetabtools.com/mcp"
    }
  }
}
```

## More from Hyperdrive (Local-First Tools, CLI & MCP)

[![7-Day Free Mac DMG Early Access · Ends Dec 27](https://img.shields.io/badge/Free%20Mac%20DMG%20Early%20Access-Ends%20Dec%2027%20PST-059669?style=flat)](https://hyperdrive.build/free-today) [![Homebrew Tap · 7 Mac Casks](https://img.shields.io/badge/Homebrew%20Tap-7%20Apple%20Silicon%20Casks-111111?style=flat&logo=homebrew&logoColor=white)](https://github.com/hyperdrive-build/homebrew-tap) [![Official MCP Registry · 39 Servers](https://img.shields.io/badge/Official%20MCP%20Registry-39%20Live%20Servers-0f766e?style=flat)](https://registry.modelcontextprotocol.io/v0/servers?search=hyperdrive-build) [![skills.sh · 46 Agent Skills](https://img.shields.io/badge/skills.sh-46%20Agent%20Skills-1d4ed8?style=flat)](https://github.com/hyperdrive-build/.github#agent-skills-skillssh--46-installable-skills)

- **7-Day Free Mac DMG Early Access (Ends Sun Dec 27, 2026 · 23:59 PST):** Try **[Statements](https://statementspdf.com/)** (local bank PDF-to-QBO/Excel), **[Lightspeak](https://lightspeak.dev/)** (offline Apple Silicon MLX dictation), **[ClearTake](https://cleartakevideo.com/)** (auto-zoom Mac screen studio), **[Deckcut](https://deckcut.com/)**, and **[Roomier](https://useroomier.com/)** via `brew tap hyperdrive-build/tap` or **[hyperdrive.build/free-today](https://hyperdrive.build/free-today)**.
- **46 Agent Skills (`skills.sh`):** `npx skills add hyperdrive-build/.github` — install any Hyperdrive skill into Claude Code, Codex, or Cursor in one command.
- **39 Official Streamable HTTP MCP Servers:** Browse the full zero-auth catalog at [`github.com/hyperdrive-build`](https://github.com/hyperdrive-build).

## License

MIT — © Hyperdrive ([hyperdrive.build](https://hyperdrive.build/))
