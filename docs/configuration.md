# Configuration

## The project file

A `contour.json` at the root of a project tells Contour what it cannot work out by itself. It is plain JSON and reads two keys, each a list of paths or globs relative to the project.

```json
{
  "reports": ["var/coverage/clover.xml", "var/mutation/*.json", "ci/**/lcov.info"],
  "generated": ["src/Generated/**", "**/*.pb.go"]
}
```

`reports` names the coverage and mutation reports a test run writes, for `contour review --coverage auto` to take when no test tool's config names them. It is read from the working tree, since the reports only exist there, and a report still has to be as new as the newest changed file.

`generated` lists changed files a tool wrote, which the Diff folds and the map leaves out, next to what `.gitattributes` (`linguist-generated`), a file's header and Jest snapshots already say. That key is read as it is on the base, so a change cannot fold its own files.

A key Contour does not know, a wrong type or a path outside the project is named in the review's limits, and the rest of the file still counts.

## Coverage and mutation reports

`contour review ... --coverage <report>` marks which changed lines ran in your tests. Pass the report your test run wrote, in lcov, Cobertura, JaCoCo or Clover format (PHPUnit writes Clover with `--coverage-clover`), and repeat the flag for several. Pass a mutation report from Stryker or Infection as well, and a line that ran but where a mutant survived gets its own amber mark.

`--coverage auto` looks for the reports itself. It reads where PHPUnit, Infection, Stryker, Jest and Vitest write theirs, tries the usual places, and takes a report when the checkout is at the head and the report is not older than the newest changed file. It says which reports it took and which it left out as too old.

Contour matches the report's files to the files in the change, also when the report was written on a CI machine with other paths. A report stays with the review for re-reviews of the same head and is dropped when the head moves.

## Rules for the proposed comments

The comments Contour proposes follow a `REVIEW.md` at the root of the project, when there is one: plain text that tells it what counts as a problem here and what to leave alone, such as "money is in cents; a float on a price is a bug" or "we do not want naming comments". Paths listed under a heading named Ignore (`- src/Legacy/`, `- **/*.generated.php`) are never commented on.

Contour reads the file as it is on the base, so a change that edits it does not steer its own review, and its note says when it followed one. The proposed comments are also checked against your ADRs and agent rules, such as `CLAUDE.md` and `AGENTS.md`.

## JavaScript and TypeScript projects

Contour reads files ending in `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.mts` and `.cts` inside Contour itself, so the project needs no build. A Vue component (`.vue`) or a Svelte component (`.svelte`) is read the same way, through its script and its template. SvelteKit's `$lib` and the aliases of `svelte.config.js` resolve without the generated `.svelte-kit` folder.

Three packs add to that. Next.js gives each page, route handler and middleware the URL that starts it. Jest finds the test files from the project's own configuration, and Vitest does the same from `vitest.config` or the `test` key of `vite.config` when the project has no Jest. Stimulus links the lines of Twig, Blade and HTML templates that name a controller to its methods.

Some things are not read yet. Vitest workspaces and projects are not followed, a file without exports has no symbols, a monorepo is read through the `tsconfig.json` at the root, and the languages Contour does not read are in the diff only.

## Settings and environment

Settings has the data folder (`~/.contour`), the port (4177, or the next free one), the AI you use, and how many analyses run at once. The command line reads the same through environment variables such as `CONTOUR_DATA`, `CONTOUR_PORT` and `CONTOUR_PROJECTS`; the [command line reference](cli.md) lists them all.

The story and the proposed comments run the `claude` CLI, which picks its credentials in this order:

1. A router or gateway: `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN`.
2. An API key: `ANTHROPIC_API_KEY`.
3. A subscription token: `CLAUDE_CODE_OAUTH_TOKEN`, made with `claude setup-token`.

A Redoc page committed next to an OpenAPI spec opens from the Diff in a new tab, served from the commit the review was made of, never from your working tree. It runs sandboxed, so it cannot reach Contour, and it loads Redoc's script and fonts from the internet when it was built with `redocly build-docs`.
