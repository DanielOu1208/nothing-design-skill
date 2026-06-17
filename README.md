# Nothing Design Skill

A portable design system skill for AI agents and coding assistants, inspired by Nothing's visual language. Monochrome, typographic, industrial.

Use it with any agent runtime that can read file-based skills or instruction folders.

![Preview](preview.gif)

## What you get

Tell your agent `/nothing-design` or say "Nothing style" and it generates UI following these principles:

- Three-layer visual hierarchy (display, body, metadata — that's it)
- Actual Nothing font references: Ndot 57 and NType 82
- Full dark and light mode token system
- Segmented progress bars, mechanical toggles, instrument-style widgets
- Output as HTML/CSS, SwiftUI, or React/Tailwind

## Install

Copy the `nothing-design` folder into your agent's skills or instructions directory:

```sh
git clone https://github.com/DanielOu1208/nothing-design-skill.git
cp -r nothing-design-skill/nothing-design <your-agent-skills-directory>/
```

For Codex, that directory is usually `~/.codex/skills/`. For other agents, use the equivalent skill, knowledge, or instruction folder supported by that tool.

The skill references the actual Nothing font family names (`Ndot 57` and `NType 82`) and expected asset filenames (`NDot-57.otf` and `NType82-Regular.otf`). The font files are not bundled; use licensed local or project-provided copies.

## What's inside

| File | |
|------|---|
| `SKILL.md` | Design philosophy, craft rules, workflow |
| `references/tokens.md` | Colors, fonts, spacing, motion tokens |
| `references/components.md` | Buttons, cards, lists, tables, overlays |
| `references/platform-mapping.md` | CSS, SwiftUI, React output mappings |

## License

MIT

## Credit

Based on the original [nothing-design-skill](https://github.com/dominikmartn/nothing-design-skill) by [Dominik Martin](https://github.com/dominikmartn).
