# stylecentcss

The lightest CSS your agent will ever write

Let your agent write the styles while Stylecent ships them as one lightweight stylesheet with the full power of atomic CSS.

## Hand it to your agent

Paste this into Claude Code, Codex or Gemini CLI at the project root:

```text
Set up Stylecent in this project.
Follow https://stylecentcss.com/docs/installation.md
and pick the Vite plugin, PostCSS or the CLI to match the build.
Then add https://stylecentcss.com/agents.md to the end
of your rules file: CLAUDE.md, AGENTS.md or GEMINI.md.
```

## Setting it up by hand

```bash
pnpm add stylecentcss -D
pnpm dlx stylecentcss init
```

## Commands

- `init`: Create `stylecent.config.mjs`.
- `build`: Build the stylesheet once.
- `watch`: Rebuild it as files change.
- `lint`: Report classes Stylecent does not generate, with the closest one that exists. `--allow "a,b"` skips your own classes.

## Documentation

Learn more at [stylecentcss.com](https://stylecentcss.com)
