# Monipix Background Remover by Monipix (`monipix-background-remover`)

Isolate subjects and remove image backgrounds with transparent cutouts, custom hex fills, and studio backdrops via Monipix.

Powered by **Monipix** Remote MCP (`https://background-remover.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-background-remover-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-background-remover-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-background-remover": {
      "url": "https://background-remover.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Remove the background from this product photo and export a clean transparent PNG cutout`
- `Isolate the person in this portrait with hair_fur refinement on a clean studio white backdrop`
- `Open Background Remover Studio to browse backdrop presets, live credits, and recent cutouts`

## Links
- Product page: https://monipix.com/tools/background-remover
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
