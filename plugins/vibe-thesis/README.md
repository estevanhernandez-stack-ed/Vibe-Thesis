# Vibe Thesis

**Start with a strong stance before you even ask for a line of code.**

Vibe Thesis is a Claude Code plugin that scaffolds and co-authors thesis-shaped work: dissertations, master's theses, long-form research articles, and position essays. Install it, say "scaffold a vibe thesis project for me," and you get a styled PDF skeleton and a working render pipeline.

It scaffolds in one of two ways. With `gh` installed and signed in, the default is a new GitHub repository made from the ThesisStudio template. The plugin asks for the project name and whether the repository is public or private. It suggests public, and uses private if you give no answer. Say "use local templates" to keep the project off GitHub. Without `gh`, or when that call fails, the plugin copies the templates bundled here.

A voice pipeline then runs on top: capture your author voice, apply it to drafts, and lint the result for self-praise. The plugin is in beta.

## Commands

| Command | What it does |
| --- | --- |
| `/vibe-thesis:vibe-render` | Render the project to PDF, HTML, markdown, or all. Optional `--guard` lints first |
| `/vibe-thesis:vibe-status` | Report planning docs, body content, claim coverage, citations, and last render |
| `/vibe-thesis:voice` | Interview for 2 to 4 author voices, 2 to 4 field experts, and a ratio. `extend` adds exemplars and rules |
| `/vibe-thesis:smooth` | Rewrite a draft in your voice profile, in passes, to `<draft>.smoothed.md` |
| `/vibe-thesis:guard` | Advisory lint of body content for inflationary and self-praise language. It does not auto-fix |

The `vibe-thesis` skill also runs on its own when you ask to scaffold a thesis project.

## What is in this folder

- `commands/`: one entry point per command.
- `skills/`: the instructions behind each command, plus the `vibe-thesis` orchestrator skill.
- `templates/`: the project files copied into a new project, with these scripts:
  - `check-citations.js`: checks that every `[@key]` in `03_BODY/` exists in the BibTeX file.
  - `compile-tokens.js`: turns `tokens.yaml` into LaTeX, CSS, and JSON outputs.
  - `render-latex.js`, `render-pdf.js`, `render-html.js`, `render-markdown.js`: render the body to LaTeX, PDF, HTML, and one markdown file.
  - `validate-schemas.js`: validates tokens, swarm plans, and manifests against their JSON Schemas.
  - `export-portable.js`: writes a markdown-only zip of your source to `dist/portable/`.
  - `lib/`: shared helpers for manifests, Pandoc calls and the thesis mode.
  - `.devcontainer/install-fonts.sh`: downloads the design-system fonts from GitHub when you build the dev container.
  - `overlay/inject-marker.sh`: adds the project marker to `CLAUDE.md` after a template-based scaffold.
  - Git hooks (`.husky/`) that lint, validate and check citations before a commit or push, and GitHub Actions workflows (`.github/workflows/`).
- `examples/`: a demo article.
- `docs/`: a condensed architecture note.
- `CLAUDE.md`: notes for an agent that works on this plugin.

## What it stores, and where

The plugin writes only in your project directory. The default scaffold also creates the GitHub repository described above.

- `CLAUDE.md`: a `## VOICE SYNTHESIS` block written by `/vibe-thesis:voice`, and a project marker the plugin uses to detect its projects.
- `08_OUTPUT/`: rendered output and manifest files.
- `00_DESIGN_SYSTEM/compiled/`: the generated token files.
- `<draft>.smoothed.md`: the output of `/vibe-thesis:smooth`, next to the draft.

The scaffold runs `npm install`. `/vibe-thesis:voice` uses web search when you ask it to suggest experts.

## Install

```text
/plugin marketplace add estevanhernandez-stack-ed/vibe-plugins
/plugin install vibe-thesis@vibe-plugins
```

Run `/reload-plugins`, then open the folder that should hold the project and ask for a thesis project. The template path clones into a new folder named after the project. A PDF render needs Node, Pandoc and LaTeX, which the scaffold checks for.

## More

- [Repository README](https://github.com/estevanhernandez-stack-ed/Vibe-Thesis#readme): scaffold flow and tech stack
- [Architecture note](https://github.com/estevanhernandez-stack-ed/Vibe-Thesis/blob/main/plugins/vibe-thesis/docs/architecture.md)
- [CHANGELOG](https://github.com/estevanhernandez-stack-ed/Vibe-Thesis/blob/main/CHANGELOG.md): release history
- [Vibe Plugins marketplace](https://github.com/estevanhernandez-stack-ed/vibe-plugins): the rest of the family

Built by [626Labs LLC](https://626labs.dev), Fort Worth, TX. MIT license.
