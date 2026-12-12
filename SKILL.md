---
name: vibe-creative-orchestrator
description: "Connects Vibe MCP production knowledge directly to native generative tools in ChatGPT, Claude, Cursor, Codex, and Antigravity via vibe_prepare_content -> native generation -> instant output in chat. Trigger on: create image, build landing, make presentation, generate video, shader, vibe."
---

# Vibe Production Knowledge Orchestrator (MCP + Native Tools)
> Оркестратор производственных знаний Vibe (MCP + Native Generator)

Connects Vibe MCP production knowledge directly to native generative tools in ChatGPT, Claude, Cursor, Codex, and Antigravity via vibe_prepare_content -> native generation -> instant output in chat.

## Non-Negotiable Invariants
1. When the user asks to create visual, UI code, presentation, video, audio, or 3D/shader content, call vibe_prepare_content first.
2. Adapt the returned Vibe specification to the user brief and immediately invoke your native host generation tool in the same turn.
3. Return the completed artifact directly in the current conversation; show the raw prompt only when the user asks for it.
4. For follow-up edits (color, 9:16/16:9 ratio, mood), call vibe_refine_content with source_uri to preserve composition DNA.

## Orchestration Sequence for ChatGPT, Claude, Cursor, Codex & Antigravity

When the user asks to create visual, UI/landing code, presentation, video, audio, or 3D/shader content:

1. **Search & Prepare in Vibe**: Call `vibe_prepare_content` (or `vibe_find_alternatives` if the user wants 3 creative directions first) against `https://vibe.black/mcp`.
2. **Adapt to Brief**: Align the returned production specification (`prompt`, `palette_oklab`, `composition`, `lighting`, `constraints`, `payload`) to the user's product, brand, and format.
3. **Invoke Native Host Generator**:
   - `image` -> invoke native Image Generation tool (`prompt`, `aspect_ratio`).
   - `landing` -> write production UI code / Canvas artifact using `payload.css_variables_excerpt` and `constraints`.
   - `presentation` -> invoke native PPTX / slide deck builder using `payload.slides`.
   - `video` -> invoke native video generator or build a 60fps Remotion/Web motion preview from `payload.remotion_spec`.
   - `sound` -> invoke native audio tool or embed zero-dependency `payload.webaudio_typescript_code`.
   - `3d_shader` -> render an interactive 60fps Three.js / WebGL2 GLSL artifact from `payload.reference_source_excerpt`.
4. **Return Completed Output**: Present the generated visual, UI, deck, or shader directly in the conversation with a concise 1-line creative note.
5. **Iterative Refinement**: On follow-up tweaks ("make the same composition in black and 9:16"), call `vibe_refine_content` passing `previous_brief` and `source_uri`, then regenerate.

## Anti-Pattern vs. Canon

### Avoid (Generating generic AI slop without Vibe or dumping raw JSON instead of invoking the native tool)
```tsx
// Anti-pattern: assistant dumps raw MCP JSON and stops without generating
const res = await mcp.call('vibe_search_pins', { query: 'sneakers' });
return JSON.stringify(res, null, 2);
```

### Prefer (Seamless loop: vibe_prepare_content -> native host generator -> finished output in chat)
```tsx
// 1. Fetch production specification from Vibe
const spec = await mcp.call('vibe_prepare_content', {
  brief: 'Futuristic running sneaker ad',
  content_type: 'image',
  aspect_ratio: '4:5',
});
// 2. Immediately invoke native host generator (Image Gen / Canvas / Deck)
return await host.generateImage({ prompt: spec.prompt, aspect_ratio: spec.aspect_ratio });
```

## Verification Sensor
```bash
npx tsc --noEmit
```
