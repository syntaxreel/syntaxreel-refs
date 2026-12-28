# syntaxreel-refs (v2.0.0)

Modular, token-efficient 3D technique references & plug-and-play recipes for **SyntaxReel Studio** (`Three.js v0.160.0`) and **Cloudflare Worker MCP**.

## Structure
- `index.json` — Master catalog (`v2.0.0`, 6 locked 3D references)
- `refs/` — Verified technique DNA, compact `params`, tested `core_snippets`, and `anti_clone_rules`
  1. `product_ceramic_drape.json` — Tabletop ceramic/glass hero, zero-clipping cloth drape & GLSL steam
  2. `living_3d_tree_precision.json` — Da Vinci branching tree, dome-normal foliage & terrain grounding
  3. `family_toon_character_factory.json` — Parametric toon character factory, guarded 2-bone IK & room staging
  4. `liquid_water_glsl.json` — River/lake GLSL water, shoreline foam & ferrofluid mercury
  5. `optical_glass_monolith.json` — Optical glass monolith, physical refraction & mobile fallback
  6. `aura_hero_bot.json` — Hard-surface ceramic hero bot & live OLED `CanvasTexture`
- `recipes/` — Shared lighting rigs, camera moves, and curated palettes

## Rules for AI Agents
- Read `index.json` first and pull **only** the 1–2 relevant `refs/<id>.json` files needed for the prompt.
- Follow `anti_clone_rules` strictly: keep the proven math, shader, rigging, and grounding techniques, while inventing original layouts, silhouettes, props, lighting, and color stories for each user prompt.
- Never draw complex human limbs with blind raw 2D Bezier coordinates; use `family_toon_character_factory` or a rigged `.glb`.
