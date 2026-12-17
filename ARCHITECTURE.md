# Architecture

What is true now and why: conventions, traps and decisions. Not a history:
finished work lives in git, the PRs and the CHANGELOG. Delete an entry when it
stops being true, and check the file it describes before acting on it.

The order of work is the open issues, lowest phase first. The writing rules
live in `AGENTS.md`.

## Before you change anything

Run `pnpm check` (`vp check`: format, lint, types), `pnpm test`, `pnpm build`
and `pnpm build:site` before believing a change works.

- **`next build` prints "Compiled successfully" and _then_ the type errors.**
  `vp check` is the one that fails on them.
- **Base UI prop names and defaults are not guessable.** Read the `.d.ts` in
  `node_modules`. `ToggleGroup` takes `multiple`, and it defaults to **false**.
- **Do not rewrite a file's line endings.** A Python `open(p, "w")` on a CRLF
  file turns a one-line change into a whole-file diff.
- **"Is it in the repo" and "is it in the package" are different questions.**
  Every package sets `files: ["dist"]`, and the bundler drops anything the
  entry does not reach. Check the built artifact, not the source, when the
  question is what a user receives.

## Cloud sessions

- **A preview host is per branch**, so a session on another branch name needs
  its preview host added to the environment.
- **Take a preview link from the Vercel bot's comment on the PR**, not from a
  pattern. A branch name that pushes the host past 63 characters is cut and
  hashed, and the pattern then gives a host that does not exist.
- **The PageSpeed API answers 429 without a key.** It needs one saved on the
  environment for `www.googleapis.com`; the web page at pagespeed.web.dev does
  not.
- **A commit from a cloud session is authored `Claude <noreply@anthropic.com>`**
  unless the session sets `user.name` and `user.email`.
- **A PR opened through the session's GitHub tool gets a session footer.**
  Re-save the body right after creating the PR.

---

## The framework

### No arbitrary values, and the scale

A class either names a value in the tables or it is not a class. That is what
makes linting decidable, and why there is no bracket syntax: `[data-open]:o-0`
fails validation and must not be built.

**384 is not arbitrary.** The base is `0.25rem` and the range is `0..384` step

1. The t-shirt aliases `sm` 40rem, `md` 48rem, `lg` 64rem, `xl` 80rem and
   `xxl` 96rem are exactly their breakpoints, and `xs` is 32rem with an `@xs:`
   query behind it, so every alias is honest. Queries emit ascending.

### Variants come from the config

- **Attribute variants are named prefixes.** A variant's `value` is
  concatenated onto the escaped class, so
  `{ prefix: "xo", value: "[data-open]" }` makes `xo:o-0` emit
  `.xo\:o-0[data-open]`. `theme.states` lets a project name its own; the
  built-in table names no library's attributes, decided 2026-09-16. Standard
  ones (`[open]`, `aria-expanded`, `aria-current`) are a candidate, where they
  do not overlap a pseudo class the table has.
- **Easings come from the config.** `ttf:` and `atf:` built-ins are the four
  CSS keywords. A curve has no CSS name, so `theme.easings` lets a project name
  its own, and refuses the keyword names so `ttf:eo` always means `ease-out`.
- `@prm:` is `prefers-reduced-motion`, beside `@pc:` for pointer.
- `translate` has no per-axis utility: `tr-*` sets both axes, and `tty-*`
  writes `transform`, which will not transition alongside `translate`.

### The reset never outranks a utility

The reset clears what the browser adds and sets nothing a utility would then
have to undo: no borders, padding or sizes on controls, no heading sizes, no
focus rule, so focus keeps the browser's outline until `fv:` replaces it. The
one visual opinion left is the disabled rule.

Every rule is at most one class's weight and comes before the utilities, so a
utility wins on order. A pseudo class stays outside `:where()`:
`:where(button, input, select, textarea):disabled` is (0,1,0).
`tests/normalize.test.ts` holds it.

**Cascade layers: no**, decided 2026-10-11. With every reset rule this light,
layers have nothing to fix, and two color classes on one element cannot be
resolved by layers. Worth thinking about: a `shorthand` then `longhand` layer
would make `pt:8` beat `p:4` in CSS rather than in `merge()`.

Outline color stays out of `tp:c`, so an outline set at rest grows in its own
color on focus instead of fading in from `currentColor`.

### Function values on a shared prefix

A named value belongs to one utility, which `tests/collision.test.ts` holds. A
`var()` value goes to the first utility on its prefix, in declaration order,
that does not set `functions: false`: `bc:var()` is `border-color`, `r:var()`
is `right`. The exception is `s:`, which is a scale because `stroke` sets
`functions: false`; `BY_VAR` in `packages/cli/src/merge-map.ts` carries it. A
utility whose values are wrapped, such as `translateX()`, sets `wrap` so a
`var()` value is wrapped too.

### The scanner

`packages/nitro/src/tokenizer.ts` is a lexer: JS-family files get a scanner
that tracks comments, escapes, template literals and regex literals, and
everything else gets a line-scoped pass, because `.mdx` is prose.

- Class names in comments are not collected, so a class that exists only in a
  comment does not generate.
- Markup inside a string, such as an `innerHTML`, is split on quotes first
  (`addString`), so `class="d:f p:4"` gives both classes.
- **A class can be valid and still generate no CSS.** `getComputedStyle` on
  the real element is the only way to tell. When something renders unstyled,
  check the built CSS for that literal before blaming the component.

### Doc comments are API

A `/** */` on an exported type is copied into the `.d.ts` and shipped, so it
is what an editor shows on hover. Deleting one removes a feature. Every editor
reads hover text through the TypeScript language server, so there is no other
channel: `Config` and `defineConfig` carry what each field is for, an
`@example` and a `@default`.

### Linting

`@stylecent/oxlint` is one file in the ESLint v9 plugin shape, because that is
the API Oxlint's JS plugins implement. Oxlint's JS plugins are alpha, so a
minor Oxlint can break it. The tests run the rules through Oxlint itself, so
the repo has no `eslint` dependency.

- **The rules are ours, everything around them is the linter's**: line and
  column, ignore comments, editor squiggles, CI annotations, the config file.
  The checking stays in nitro's `validateClasses`; the plugin is a reporting
  shell, never a second table.
- **Rules are named for what they forbid**: `no-unknown-classes`,
  `no-inline-styles`. Every rule takes `allow` (exact names, a trailing `*`
  for a prefix) and `message` with `{{className}}`, `{{property}}` and
  `{{suggestions}}`.
- **A message is written for whoever fixes it, agent or person**: what is
  wrong, what to use instead, where to look. Agents reach zero violations in
  one round when the error names the replacement.
- Classes are read from attributes and from `cn`, `cx`, `clsx`, `classNames`,
  and `merge` only when imported from `stylecentcss/merge`.
- **Each file gets the `stylecent.config.mjs` nearest above it**, or the
  defaults. Rules are synchronous, so the config is loaded with `require()` of
  ES modules, which needs Node 20.19 or 22.12; the package declares it. A
  config that fails to load stops the lint with its path.
- `validateClasses` rebuilds nitro's tables on every call, about 5ms, so the
  plugin checks a file's classes once on `Program:exit` and caches verdicts
  per config.
- `no-inline-styles` reports only properties a utility writes, naming the
  class when one writes the exact value. Custom properties pass.
- Biome cannot run `no-unknown-classes`: its plugins are GritQL only, with no
  way to call JavaScript.

Rules worth adding: `no-raw-colors` where a project declares theme colors, and
`require-static-classes` for a class built from a value the linter cannot read.

### CLI output

Every sentence the CLI prints is in `messages.ts`, which
`tests/copywriting.test.ts` reads. `@clack/prompts` and `picomatch` are dev
dependencies bundled into `cli.mjs`, so installing `stylecentcss` adds no
packages. `watch` watches the folder each `source` glob starts in and reloads
the config when it changes.

---

## Releasing

**The CLI and config package is `stylecentcss`**: npm refused `stylecent` as
too close to an existing package. The command people type is `stylecent`.

**Cutting a release is `pnpm bump <version>` then `pnpm release`.** `release`
reads the version from `package.json`, takes that section of `CHANGELOG.md`
verbatim, and drafts the GitHub Release whose Publish button fires
`publish.yml`. It refuses on a dirty tree, a branch other than `main`, `main`
and `origin/main` disagreeing, an existing tag, a missing changelog section or
a `package.json` the bump missed. Nothing about the release is typed by hand.
`pnpm release` and `pnpm bump` read only the `packages/*` folders that hold a
`package.json`, so a leftover folder stops them.

**Pack with pnpm, publish with npm.** pnpm cannot publish through OIDC; npm
can, and Node 22's bundled npm is too old, so the workflow installs a current
one. `npm publish` on a workspace would ship `workspace:*` verbatim, so
`pnpm pack` writes every tarball into one folder and a loop publishes each;
npm reads the name out of the file.

**Publishing is Trusted Publishing**, configured per package on npmjs.
`npm view <pkg>@<version> _npmUser` names `GitHubActions` with a
`trustedPublisher` entry when OIDC published it.

**`repository.url` has to name the repo exactly, and a redirect does not
count.** Provenance makes npm refuse the upload when the two differ, with a
`422` on the last step after types, tests, build and pack all pass.

**npm stages a first publish**: a new name shows a `0.0.0-stage` placeholder
until the real version lands, and its page can lag behind `npm view`.

**Check the Actions run and `npm view <pkg> version`**, not the releases page,
before believing a version shipped.

**GitHub's "Generate release notes" button does not write notes.** It lists
merged PRs only. The CHANGELOG is the source of the release notes.

**The packages ship unminified**, one statement per line. An app's bundler
minifies its dependencies anyway and the CLI runs in Node, so minifying saved
nothing and only hid the code from audits and stack traces.

## Vite+

`vp pack`, `vp test`, `vp fmt` and `vp lint`, configured in one
`vite.config.ts`; pnpm stays underneath.

- `fmt` is `useTabs: true, printWidth: 80`. It skips `**/*.mdx`, because it
  fills the empty fences the site's build writes into.
- `lint` skips `tests/fixtures`, the sample apps the lint tests run on.
- `fmt` and `lint` live in the root config and `pack` in each package's own;
  Vite+ ignores a package-level `fmt` or `lint` in `vp check`.
- `oxlint` stays a root dependency: the lint plugin test runs the real binary,
  as users do.
- The test runner needs Node 22.18 or later; the published `engines` are
  lower, since only the tests need it.
- `@stylecent/vite` develops against Vite+'s core through the workspace
  override. Its published `peerDependencies` range is untouched.

---

## The site

`apps/stylecentcss.com`. Paths here are inside it.

### Utility pages

- **Utility pages are rows** in `src/utils/utility-pages.mjs`: slug,
  description and category, with the title, property and Baseline path
  defaulting from the slug. `src/utils/docs.ts` merges them with
  content-collections' docs, so the route, sidebar, search, `.md` twins,
  `llms.txt` and the sitemap read one list. A page with prose of its own is an
  MDX file. `tests/reference.test.ts` fails a core property with neither.
- **A utility page is Baseline, Reference and Variants.** Reference holds every
  class of its first property; past 12 rows it scrolls under a sticky header.
  Every row renders: all 387 of Margin cost 9 KB of gzipped HTML. The `.md`
  twin keeps every class.

### Menu bundle

content-collections' generated module imports every page's MDX, so its writer
hook adds `import "server-only"` (`content-collections.ts`). A client component
that reaches it fails the build instead of shipping every page to the browser.

### Build and content

- **`scripts/check-sidebar.mjs` runs before `next build`.** Every content page
  is in the sidebar config exactly once.
- **`mdxToMarkdown` stays client-safe**: nothing reachable from
  `mdx-components.tsx` may import `node:fs`. It parses with remark and prints
  with remark-stringify; tables we build go in as raw nodes.
- **pnpm only** in examples: one plain fence, `pnpm add X -D`, `pnpm dlx X`. A
  CI example needs `pnpm/action-setup` before `pnpm install`.
- **An example earns its place when it shows what the reference table cannot
  say.**
- **Color System** is the palette page, `/docs/color-system`; `/docs/color` is
  the text-color utility. Families run Warm, Cool and Neutral, core's order,
  held by a test on `COLOR_GROUPS` in `src/utils/colors.ts`.
- **content-collections stays**, decided 2026-10-11: it builds every document
  in under 200ms, and dropping it saves at most 3% of the build.
- **Next stays**, decided 2026-10-12, after a spike on another framework showed
  no gain a visitor would notice. If blocking time ever matters, first stop
  prefetching every sidebar link in view.
- **No blog and no releases page.** Release notes live in the GitHub releases.

### Chrome

- **Inset frames**: code blocks, callouts, reference tables, the search dialog
  and the color drawer sit in a grey frame with a white sheet inside
  (`src/components/ui/inset.ts`).
- **Code theme**: one blue at several depths plus black; light strings and
  greys darkened to pass AA (`src/themes/`). Code fences drop their trailing
  newline, so no empty last line.
- **Page actions**: Copy page, View as Markdown and the two chat links close
  the table of contents as plain links; phones keep the split button under the
  title.
- **Steps**: "Step N of M" above a bold title, one column.
- **Search**: one narrow column about five rows tall, no details pane, no key
  footer. Its backdrop and the color drawer's are dimmed and blurred; the
  navbar is solid, no blur.
- **Sidebar**: Get Started, Theming & Variants (Customization and Variants as
  one flat category), Handbook, then the utilities. No section icons, no
  dividers beside the table of contents or under the navbar.
- **Navbar**: the version is a badge beside the name; GitHub is an icon button.
- **Color drawer**: a flyout from the right with Hex, RGB, HSL and OKLCH rows
  and the white and black text contrast.
- **Logomark**: two overlapping rounded sheets at .7 opacity in `mark`
  (`#2563eb`, `#5b8cff` in dark), `src/components/ui/logomark.tsx`. The GitHub
  org avatar is the same mark, white on the blue.
- **Dark mode** is Graphite, a neutral grey ground. Raised things keep the
  light edge on top, wells sink with the dark edge on top, and blue keeps its
  job.

### Phone menu

`src/components/ui/mobile-sheet.tsx` is Base UI's Drawer, swiped down to
close.

- The popup is 3rem taller than the space it fills and sits 3rem below the
  viewport, so a swipe up past the top does not show a gap.
- It moves by `transform` (`tty:`), the property `tp:t` transitions. Offstage
  is `100% - 3rem + 2px`.
- A close takes `400ms` scaled by the swipe's strength, and the backdrop fades
  with the swipe's progress. `@prm:tp:none` drops both transitions.

### Icons at 16px

Site icons come from `src/icons.tsx`: Tabler outline, wrapped by `line()` at a
1.5 stroke, and set at `w:4 h:4`, 16px. Tabler draws on a 24px grid, so 1.5
renders as a 1px line at 16px; Tabler's own 2 renders 1.33px and reads heavy.

---

## Traps

- **A stacked PR can report itself merged and never reach `main`.** Branch
  from `main`, target `main`; `git cat-file -e origin/main:<file>` tells.
- **A merge resolution can silently drop design.** When both sides touched a
  file, diff the result against each parent.
- **`git checkout <sha> -- path` writes the index too**, so old files come
  back staged.
- **On Windows, stopping a background task does not kill the `next dev`
  child.**
- **Write probes to a `.mjs` file, never a bash heredoc**: backslashes get
  mangled.
- **Verify positioned things by comparing bounding rects**, not by eye.
- **Base UI tooltips and Autocomplete popups do not open under synthetic
  pointer events**, so open them by hand before shipping.

## Decided

- **Prefix syntax stays**, decided 2026-10-27: hyphenated prefixes (`bs-o`,
  `min-w`) and prefixes shared by several properties, told apart by value. A
  one-prefix-per-property rewrite turned rare properties into 3 and 4 letter
  prefixes. Readability comes from editor hover instead.
- **Gradients are dropped**, decided 2026-11-02: `bi-lg:` covers them.

## Rejected. Do not rebuild

- **Replacing a dependency with our own code to save bytes.** Weigh a package
  by what it costs to own, not by what it weighs.
- **A releases page.** It re-rendered the CHANGELOG GitHub already renders.
- **A "For LLMs" page.** Get Started links `/llms.txt` and `/agents.md`.
- **Driving the sidebar from frontmatter.** Section order would still need a
  config file.
- **Arbitrary values.** See "No arbitrary values, and the scale".
