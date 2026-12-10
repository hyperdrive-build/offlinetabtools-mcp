# OfflineTabTools MCP — Zero-Upload Utilities & Deterministic Calculators

Official [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server for **[OfflineTabTools](https://offlinetabtools.com/)** — 42 zero-upload browser utilities (PDF merge/redactor/compressor, bank statement CSV cleaner, EXIF scrubber, AES-256 vault, SRT cleaner, Schedule C tax & mileage calculators) built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Suite:** [offlinetabtools.com](https://offlinetabtools.com/)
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

## License

MIT — © Hyperdrive ([hyperdrive.build](https://hyperdrive.build/))
