# vibe.black MCP

Official remote **Streamable HTTP MCP** server (`https://vibe.black/mcp`), **NLWeb** endpoint (`https://vibe.black/ask`), and **A2A** gateway (`https://vibe.black/.well-known/agent.json`) for **[vibe.black](https://vibe.black)** - a creative and UI engineering platform with **9 production libraries** indexed by a 4-channel multimodal hybrid search engine (BM25 + Trigram + 768D Multimodal Vectors + OKLab color math).

- **Zero-Key Freemium:** Connect `https://vibe.black/mcp` immediately with **no API key and no signup required** (40 req/day/IP, or run `vibe_provision_workspace_key` inside your agent for a dedicated 60 req/day workspace key).
- **Vibe Pro:** 5,000 req/day and full unlocks via `Authorization: Bearer vibe_live_<KEY>` at [https://vibe.black/?modal=pricing](https://vibe.black/?modal=pricing).

---

## Multilingual Summary (EN · RU · 简体中文)

- **English:** `vibe.black MCP` connects Claude, Cursor, ChatGPT, Gemini, DeepSeek, Kimi, Qwen, Perplexity, Codex, Antigravity, Windsurf, Trae, and OpenClaw to 9 curated libraries: 1,900+ OKLab visual photography prompts & multi-shot two-part campaigns, `@handle` character/object passports, 650+ 30fps video & Remotion motion recipes, 60 zero-KB Web Audio TypeScript + 48kHz Opus UI sounds, 8 W3C DTCG/OKLCH UI design systems, 40 modular 16:9 slide templates, Three.js 3D scenes, WebGL2 GLSL shaders, and 25 `SKILL.md` agent playbooks.
- **Русский:** `vibe.black MCP` подключает ИИ-агентов (Claude, Cursor, ChatGPT, Gemini, DeepSeek, Kimi, Qwen, Perplexity, Codex, Antigravity) к 9 библиотекам [vibe.black](https://vibe.black) без обязательной регистрации: 1 900+ фото-промптов с точным цветом OKLab и двухчастными кампейнами (база мира + кадры меню/фэшн), паспорта объектов `@handle`, 650+ видео-рецептов 30fps, 60 ИИ-звуков (0-KB Web Audio TS + Opus), 8 дизайн-систем DTCG/OKLCH, 40 шаблонов презентаций 16:9, 3D-сцены Three.js, WebGL2 GLSL-шейдеры и 25 скиллов `SKILL.md`.
- **简体中文:** `vibe.black MCP` 为 Claude、Cursor、ChatGPT、Gemini、DeepSeek、Kimi、通义千问 Qwen、豆包、Perplexity、Codex、Trae、OpenClaw 等 AI 编程与创意助手提供免注册即连的 Streamable HTTP MCP 服务（`https://vibe.black/mcp`），覆盖 9 大生产级资产库：1,900+ OKLab 摄影提示词与双段式商业套图（餐饮微距菜单、白底日韩料理、时尚胶片）、`@handle` 角色资产护照、650+ 30fps 视频与 Remotion 配方、0-KB WebAudio UI 音效、8 套 W3C DTCG/OKLCH 设计系统、16:9 演示模板、Three.js 3D 场景、WebGL2 着色器及 25 份 `SKILL.md` 技能手册。

---

## Quick Connect (Zero API Key Required)

### Cursor / Claude Desktop / Windsurf / Cline / Trae (`mcp.json`)

```json
{
  "mcpServers": {
    "vibe": {
      "url": "https://vibe.black/mcp"
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http vibe https://vibe.black/mcp
```

### OpenAI Codex / Antigravity / VS Code Copilot

Point your MCP Streamable HTTP client to:

```text
https://vibe.black/mcp
```

*(Optional Pro header: `Authorization: Bearer vibe_live_<YOUR_KEY>`)*

### ChatGPT / DeepSeek / Kimi / Qwen / Perplexity (No-MCP Web & NLWeb Mode)

Any web-browsing LLM or autonomous agent can query the catalog directly without MCP setup:

- **NLWeb Natural Language Search (JSON + Schema.org):** `https://vibe.black/ask?query=sushi+white+studio&limit=12`
- **Unified Multimodal Search (Text + OKLab Hex + Image Base64):** `https://vibe.black/api/vibe/search?q=minimal+dark+dashboard+ui`
- **AI Discovery Manifests:**
  - `https://vibe.black/llms.txt`
  - `https://vibe.black/llms-full.txt`
  - `https://vibe.black/.well-known/mcp/server.json`
  - `https://vibe.black/.well-known/agent.json`
  - `https://vibe.black/openapi.json`

---

## What's Inside the 9 Libraries (29 MCP Tools)

| # | Library | Web View | Highlights & Agent Capabilities |
| :- | :--- | :--- | :--- |
| 1 | **Visual Pins & Campaigns** | [vibe.black](https://vibe.black/) · [Campaigns](https://vibe.black/?tab=campaigns) | 1,900+ structured 5-node photo scenes, OKLab perceptual color search, and multi-shot Two-Part Campaigns (locked camera/optics/grain base + per-shot scenes). |
| 2 | **Entity Passports (`@handle`)** | [vibe.black/entities](https://vibe.black/entities) | Multi-angle `#FFFFFF` isolation plates and VFX clean plates for consistent characters, apparel, and products. |
| 3 | **30fps Video & Motion** | [vibe.black/video](https://vibe.black/video) | 650+ director camera trajectories, lighting cues, and programmatic Remotion / Veo / Sora / Kling motion recipes. |
| 4 | **Hybrid AI Sounds** | [vibe.black/sounds](https://vibe.black/sounds) | 60 tactile UI clicks, chimes, transitions, and procedural 0-KB TypeScript Web Audio synthesizers + 48kHz Opus/MP3. |
| 5 | **DTCG / OKLCH Design Systems** | [vibe.black/systems](https://vibe.black/systems) | 8 production design systems (`Discord`, `Notion`, `ChatGPT`, `iOS`, `Graphite`, `Lumina`, `Violet`, etc.) exported as W3C DTCG JSON, CSS variables, or React kits. |
| 6 | **16:9 Slide Compiler** | [vibe.black/presentations](https://vibe.black/presentations) | 40 Swiss-grid 16:9 slide layouts (`8x6` grid) compilable to crisp `.pptx` decks and web presentations. |
| 7 | **Interactive 3D** | [vibe.black/3d](https://vibe.black/3d) | Procedural Three.js / React Three Fiber & GLB scenes with inspectable source code. |
| 8 | **WebGL2 GLSL Shaders** | [vibe.black/shaders](https://vibe.black/shaders) | 60fps procedural WebGL2 fragment shaders ready to drop into landing pages and hero sections. |
| 9 | **Agent Skills (`SKILL.md`)** | [vibe.black/skills](https://vibe.black/skills) | 25 universal engineering & art-direction playbooks compatible with Claude Code, Cursor, Codex, and Antigravity. |

---

## Key MCP Tools Exposed by `https://vibe.black/mcp`

- `vibe_search_assets` - Cross-library 4-channel hybrid RRF search (BM25 + Trigram + 768D Multimodal Vector + OKLab color distance + Cross-Modal photo similarity).
- `vibe_get_asset` / `vibe_resolve_uri` - Resolve any `vibe://<library>/<id>` URI into normalized Vibe Asset Format v1.0 payloads.
- `vibe_provision_workspace_key` - Auto-provision a free `vibe_free_*` workspace token (60 req/day) directly from your IDE agent.
- Specialized tools across all libraries: `vibe_search_pins`, `vibe_get_pin`, `vibe_list_entities`, `vibe_get_entity`, `vibe_search_videos`, `vibe_list_sounds`, `vibe_get_sound_code`, `vibe_list_systems`, `vibe_get_system_tokens`, `vibe_list_slide_templates`, `vibe_list_skills`, `vibe_get_skill`.

---

## Links & Support

- **Platform:** [https://vibe.black](https://vibe.black)
- **Agent & API Hub:** [https://vibe.black/agents](https://vibe.black/agents)
- **MCP Guide:** [https://vibe.black/mcp-guide](https://vibe.black/mcp-guide)
- **Terms & Commercial License:** [https://vibe.black/?modal=terms](https://vibe.black/?modal=terms) · [https://vibe.black/?modal=license](https://vibe.black/?modal=license)
