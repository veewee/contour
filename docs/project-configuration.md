# Project configuration

Contour reads three things from a project to tune a review, and each is optional. `contour.json` tells it where your reports and generated files are, `REVIEW.md` tells it what counts as a problem in this project, and the decision records and agent rules you already keep are read as they are.

For the app itself, see [Settings](settings.md).

## contour.json

A `contour.json` at the root of the project is plain JSON and reads two keys, each a list of paths or globs relative to the project.

```json
{
  "reports": ["var/coverage/clover.xml", "var/mutation/*.json", "ci/**/lcov.info"],
  "generated": ["src/Generated/**", "**/*.pb.go"]
}
```

A key Contour does not know, a wrong type or a path outside the project is named in the review's limits, and the rest of the file still counts.

### reports

The coverage and mutation reports a test run writes. [`contour review --coverage auto`](cli.md#review) takes them when no test tool's config names them. The marks it adds to a review are described in [Reviewing a change](reviewing.md#coverage-and-mutants). The list is read from the working tree, since the reports only exist there, and a report still has to be as new as the newest changed file.

`--coverage auto` looks for the reports itself. It reads where PHPUnit, Infection, Stryker, Jest and Vitest write theirs, tries the usual places, and takes a report when the checkout is at the head and the report is not older than the newest changed file. It says which reports it took and which it left out as too old.

To name a report yourself, pass `--coverage <report>`, in lcov, Cobertura, JaCoCo or Clover format (PHPUnit writes Clover with `--coverage-clover`), and repeat the flag for several. Add a mutation report from Stryker or Infection, and a line that ran but where a mutant survived gets its own amber mark.

Contour matches the report's files to the files in the change, also when the report was written on a CI machine with other paths. A report stays with the review for re-reviews of the same head and is dropped when the head moves.

### generated

Changed files a tool wrote. The Diff folds them and the map leaves them out, next to what `.gitattributes` (`linguist-generated`), a file's header and Jest snapshots already say. A file listed here is labelled "generated, per contour.json". The key is read as it is on the base, so a change cannot fold its own files.

## REVIEW.md

The comments Contour proposes follow a `REVIEW.md` at the root of the project, when there is one: plain text that tells it what counts as a problem here and what to leave alone, such as "money is in cents; a float on a price is a bug" or "we do not want naming comments".

Paths listed under a heading named Ignore (`- src/Legacy/`, `- **/*.generated.php`) are never commented on.

Contour reads the file as it is on the base, so a change that edits it does not steer its own review, and the review's note says when it followed one.

## Decision records and agent rules

The proposed comments are checked against your ADRs and agent rules, such as `CLAUDE.md` and `AGENTS.md`. A decision worth keeping that nobody wrote down yet is pointed out, with where it belongs, and a review comment that could be a rule comes back as one, which you apply or keep as a one time comment.

The [History view](reviewing.md#history-of-the-changed-lines) reads the decision records in the repository too, in folders such as `docs/adr`, `docs/decisions` or `adr`, and shows the ones that name the file or the class.
