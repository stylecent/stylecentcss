<a href="https://www.stylecentcss.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.stylecentcss.com/og-dark.png">
    <img src="https://www.stylecentcss.com/og.png" alt="Stylecent">
  </picture>
</a>

# Stylecent

The lightest CSS your agent will ever write

Let your agent write the styles while Stylecent ships them as one lightweight stylesheet with the full power of atomic CSS

[Get started](https://www.stylecentcss.com/docs/get-started) • [Documentation](https://www.stylecentcss.com/docs/installation)

## Hand it to your agent

Paste this into Claude Code, Codex or Gemini CLI at the project root:

```text
Set up Stylecent in this project.
Follow https://stylecentcss.com/docs/installation.md
and pick the Vite plugin, PostCSS or the CLI to match the build.
Then add https://stylecentcss.com/agents.md to the end
of your rules file: CLAUDE.md, AGENTS.md or GEMINI.md.
```

Your agent installs Stylecent, learns its rules and writes the styles from then on.

## Teach it once

An agent that loads skills learns Stylecent from the skill:

```bash
npx skills add stylecent/stylecentcss.com
```

Or add [agents.md](https://www.stylecentcss.com/agents.md) to the rules file your agent already reads.

## Check its work

Every class your agent writes is checked against what Stylecent generates, with the closest match for any it gets wrong:

```bash
pnpm dlx stylecentcss lint
```

The rules tell the agent to run it, and it belongs in CI too. In an editor, [`@stylecent/oxlint`](packages/oxlint) reports the same as you type.

## Setting it up by hand

```bash
pnpm add stylecentcss -D
pnpm dlx stylecentcss init
```

[Installation](https://www.stylecentcss.com/docs/installation) covers Vite, PostCSS & the CLI.

## Workspace

| Folder                                           | Contents                                         |
| ------------------------------------------------ | ------------------------------------------------ |
| [`packages/cli`](packages/cli)                   | `stylecentcss`, the CLI and `stylecentcss/merge` |
| [`packages/core`](packages/core)                 | `@stylecent/core`, the utility definitions       |
| [`packages/nitro`](packages/nitro)               | `@stylecent/nitro`, the CSS generator            |
| [`packages/vite`](packages/vite)                 | `@stylecent/vite`, the Vite plugin               |
| [`packages/postcss`](packages/postcss)           | `@stylecent/postcss`, the PostCSS plugin         |
| [`packages/oxlint`](packages/oxlint)             | `@stylecent/oxlint`, lint rules for Oxlint       |
| [`apps/stylecentcss.com`](apps/stylecentcss.com) | The documentation site                           |
| [`skills/stylecent`](skills/stylecent)           | The agent skill                                  |

## Contributing

```bash
pnpm install
pnpm dev:site   # the documentation site
pnpm test       # the packages; pnpm test:site for the site
pnpm check      # format, lint & types
```

## License

This project is licensed under the [MIT License](LICENSE).
