# Best skills & AI resources

Curated list of skills, plugins and tools worth reusing. One row per resource: what it is,
where it lives, and when it actually earns its place in a workflow.

| Resource | URL | Description | Usefulness |
|---|---|---|---|
| `diagram-design` | https://github.com/cathrynlavery/diagram-design | Claude Code plugin/skill (also Codex, Factory Droid, Pi) with 39 editorial diagram types — architecture, flowcharts, timelines, Sankey, Wardley maps. Renders self-contained HTML/SVG with no external dependencies, learns brand colours and typography from a site during onboarding, imports and redraws existing draw.io or Mermaid diagrams, and exports PNG/SVG for slides, Figma or social. | Replaces the default "generic rounded boxes" output when a diagram has to be shown to someone outside the team — PRD illustrations, architecture in a PR body, flows in `docs/flows/`. Offline-safe files, so they can be committed and opened anywhere. |

## Installing `diagram-design`

```bash
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

Org marketplaces and local editable installs are supported too — see the repo README.
Note that Codex needs the SSH URL for private marketplaces; this one is public, so the
shorthand works in both.
