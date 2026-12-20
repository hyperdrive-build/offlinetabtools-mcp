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

[![UGCam Slides · npx ugcam-slides](https://img.shields.io/badge/UGCam%20Slides-npx%20ugcam--slides-111111?style=flat&logo=tiktok&logoColor=white)](https://getugcam.com/slides/?utm_source=github&utm_medium=readme_badge&utm_campaign=ugcam_slides) [![Official MCP Registry · 39 Servers](https://img.shields.io/badge/Official%20MCP%20Registry-39%20Live%20Servers-0f766e?style=flat)](https://registry.modelcontextprotocol.io/v0/servers?search=hyperdrive-build) [![skills.sh · 45 Agent Skills](https://img.shields.io/badge/skills.sh-45%20Agent%20Skills-1d4ed8?style=flat)](https://github.com/hyperdrive-build/.github#agent-skills-skillssh--45-installable-skills)

- **[UGCam Slides](https://getugcam.com/slides/?utm_source=github&utm_medium=readme&utm_campaign=ugcam_slides)** — Turn any product pitch or App Store URL into a 6-slide 1080×1920 TikTok Photo Mode & Instagram Reels carousel locally via browser studio or `npx -y ugcam-slides mcp` ([`io.github.hyperdrive-build/ugcam-slides`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hyperdrive-build/ugcam-slides)).
- **45 Agent Skills (`skills.sh`):** `npx skills add hyperdrive-build/.github` — install any Hyperdrive skill into Claude Code, Codex, or Cursor in one command.
- **39 Official Streamable HTTP MCP Servers:** Browse the full zero-auth catalog at [`github.com/hyperdrive-build`](https://github.com/hyperdrive-build).

## License

MIT — © Hyperdrive ([hyperdrive.build](https://hyperdrive.build/))
