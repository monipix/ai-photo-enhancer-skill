# Monipix Photo Enhancer (`monipix-photo-enhancer`)

One-click AI photo enhancement: denoise, deblur, sharpen faces, balance lighting and color, and boost clarity up to 4x with Monipix.

Powered by **Monipix** Remote MCP (`https://photo-enhancer.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-photo-enhancer-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-photo-enhancer-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-photo-enhancer": {
      "url": "https://photo-enhancer.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Enhance this blurry low-light photo with denoise, deblur, and balanced lighting at 2x clarity`
- `Restore this faded portrait with natural face clarity and color balance using old_photo_restore`
- `Open Monipix Photo Enhancer Studio to see enhancement presets, live credits, and recent results`

## Links
- Product page: https://monipix.com/tools/photo-enhancer
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
