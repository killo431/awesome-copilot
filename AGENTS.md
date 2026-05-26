## Cursor Cloud specific instructions

This is a **content curation repository** (not a runnable application). It contains curated GitHub Copilot customizations (agents, prompts, instructions, chat modes, collections) plus Node.js build tooling in `eng/`.

### Key commands

All commands are in `package.json`:

| Command | Purpose |
|---|---|
| `npm run build` | Regenerate all README tables from content files (alias: `npm start`) |
| `npm run collection:validate` | Validate all collection YAML manifests against the JSON schema |
| `npm run collection:create -- <id>` | Scaffold a new collection |

### CI checks (run locally before pushing)

1. `npm run collection:validate` — all 28 collections must pass
2. `npm run build` — must produce no git diff (README tables must be up to date)
3. Line endings — all `.md` files must use LF, not CRLF. Run `bash scripts/fix-line-endings.sh` if needed.

### Notes

- There is no lint command, test suite, or dev server — the "build" is the primary verification step.
- The build script (`eng/update-readme.mjs`) reads frontmatter from all content files and regenerates the README doc tables. If you add or modify content files, always run `npm run build` and commit the resulting README changes.
- The project uses `package-lock.json`; use `npm ci` (or `npm install`) as the package manager.
