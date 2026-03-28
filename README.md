# vela-knowledge-base

This repository is the Knowledge Graph Data Layer for the Vela knowledge product. It stores nodes (knowledge concepts) and graph relationships separately from any presentation layer — designed as a graph-native content store, not a docs site.

Purpose
- Store `node` content and `meta.json` for each node
- Store `graph/edges.json` as the canonical relationship layer
- Store `taxonomy/layers.json` as the UI classification layer
- Provide a small, stable, and extensible schema for programmatic consumption by frontends and AI systems

Repository structure

```
vela-ai-content/
├── nodes/                 # All knowledge nodes (each node has index.md and meta.json)
├── graph/                 # Relationship layer (edges.json)
├── taxonomy/              # UI classification (layers.json)
├── index.json             # Global index (fast node listing)
```

Node schema (minimal)
- `meta.json` fields: `id`, `title`, `type`, `layers`, `tags`, `aliases`, `status`, `importance`

MDX vs MD
- Primary: `index.md` for compatibility
- Optional: support `index.mdx` for nodes that need React/interactive components
- Loader preference: use `index.mdx` if present; otherwise fall back to `index.md`

Internationalization (i18n) — recommendation

- Recommendation: keep a single GitHub repository (do not split into separate repos per language). A single repo preserves a single graph, avoids duplication, and makes cross-language links and graph operations straightforward.
- Per-node content layout (recommended, scalable and simple):

	nodes/{id}/
		meta.json            # language-agnostic metadata (id, tags, layers, etc.)
		content/
			zh/
				index.md         # Chinese content
			en/
				index.md         # English content

- Alternate (filename suffix): `nodes/{id}/index.zh.md` and `index.en.md` — slightly simpler but less tidy at scale.
- Metadata localization: keep `meta.json` language-agnostic where possible; for localized fields (title, summary) either:
	- add localized keys: `title: { "zh": "...", "en": "..." }`, or
	- add a `locales` object mapping to localized metadata files (e.g. `meta.zh.json`).

How to load (frontend)
- Frontend reads `meta.json` to build the node list and `graph/edges.json` for relationships.
- When rendering a node, prefer the requested locale path (e.g. `nodes/{id}/content/en/index.md`); if missing, fall back to default locale (zh or en) or a language-neutral `index.md`.

Contributing (i18n)
- Add localized content under `nodes/{id}/content/{locale}/index.md`.
- Update `index.json` or a localization-aware index if you add many localized entries.

How to use (frontend MVP)
1. Load `index.json` (or fetch all `nodes/*/meta.json`)
2. Load `graph/edges.json`
3. Build in-memory graph and render: left = markdown, right = related nodes

Contributing
- Add new nodes under `nodes/{id}/` with `meta.json` and `index.md` or `index.mdx`
- Update `graph/edges.json` to add relationships
- Update `taxonomy/layers.json` to change UI categorization

License
- (Add license text here)
