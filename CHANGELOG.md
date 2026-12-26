# Changelog

All notable changes to this extension are documented here. The version is
`extension.yml`'s, and each release is the tag `v<version>`, whose archive is
what Spec Kit installs.

## [0.10.0] - 2026-12-27

### Changed

- **The tools are spec-guard 0.39.0 and spec-graph 0.32.1**, pinned by the
  setup, the CI template and the fixture. The CI job's steps and exit codes
  are the same, and the feature specs, plans and tasks Spec Kit writes read
  as they did.
- **spec-guard 0.39.0 can turn the job's rules step red** over code that
  passed, where a rule of the constitution, a spec or an ADR now finds code
  that was taken for a part of a comment or a string:
  - A line comment ends where its language ends a line: at a lone CR in most
    languages, at U+2028 and U+2029 too in JavaScript and TypeScript, and at
    those and U+0085 in C#. The code after it is read. Where the compilers of
    a language disagree, as those of C, C++ and SQL do, the text after a lone
    CR counts as code.
  - A JavaScript or TypeScript string that a backslash continues over a CRLF
    is read to its end, and the code after it is read as code.
  - An apostrophe in a C# directive, as in `#region it's`, no longer hides
    each `using` below it from an import rule.
  - A `min` or an `expected` fails where only a `#` comment in a script whose
    `#!` line runs `php` met it, or an empty match after a lone CR that ends
    the file.

  Remove what the rule finds or, where it may stay, raise the `expected`, the
  `max` or the baseline entry that did not count it. If your compiler reads
  the text after such a character as comment, delete the character, which
  most editors do not show; do not turn it into a line end, which makes the
  text code. Lower a `min` or an `expected` that now fails, or name what the
  code has.
- **spec-graph 0.32.1 changes no finding.** It mends how long a run can take,
  and finds the same markers at the same places.

## [0.9.0] - 2026-12-22

### Changed

- **The tools are spec-guard 0.38.0 and spec-graph 0.32.0**, pinned by the
  setup, the CI template and the fixture. The CI job's steps and exit codes
  are the same, and the feature specs, plans and tasks Spec Kit writes read
  as they did.
- **spec-guard 0.38.0 can turn the job's rules step red** over a constitution
  or a document under `specs/` that passed:
  - A `<!-- @...` comment left open over a rule is an `invalid-directive`,
    whatever its kind, such as `<!-- @todo` or a requirement's
    `<!-- @spec-item`, and so is a rule with no `-->` after it. The rules it
    took in were not read before. Close it with `-->`, and a quote left open
    in it, where the finding says. A `<!-- @todo` that names `<!-- @assert`
    in its prose is refused too: name `@assert` without its `<!--`.
  - A rule after an escaped example with no `-->` of its own, such as
    `\<!-- @todo` in prose, is read now, and fails where the code breaks it.
    Fix the code, or amend the rule.
  - One rule stops without a finding: one with a code span between its
    escaped `<!--` and its `@`. Search for it, and write a rule that is
    meant without the backslash and the code span.
- **spec-graph 0.32.0 changes what a project that added `registers` to the
  template's `.spec-graph.json` sees**; the template configures none:
  - `spec-graph check` warns of a register in `registers.files` it did not
    read, `unread-register`, and of a table line in a register it counted no
    row on, `uncounted-register-row`. The template's job does not run
    `--strict`, so these warn and do not fail it.
  - A release step, `check --release`, fails on both, whatever
    `.spec-graph.json` or a baseline says, so one that passed can fail. Give
    the register back to the run, give each row a key of its own, leave an
    empty line under each table, and move a table that is no register's out
    of the file, or pass `--rule <rule>=off` in the release step itself.
    `duplicate-key` keeps its configured severity there again, and a row
    left out for its key fails the step as `uncounted-register-row`.
  - A pattern in `registers.files` led by `**` now matches under
    `node_modules/`, `vendor/`, `build/`, `dist/` and the other directories
    the walk skips by default: keep a copy there out with
    `!**/<directory>/**` in `registers.files`, such as
    `!**/node_modules/**`.

## [0.8.0] - 2026-12-20

### Changed

- **The tool is spec-graph 0.31.0**, pinned by the setup, the CI template
  and the fixture; spec-guard is the 0.37.0 that 0.7.0 pinned. The CI job's
  steps and exit codes are the same, and the feature specs, plans and tasks
  Spec Kit writes read as they did. For what else a Spec Kit project holds:
  - Under `check --release`, `unmet-release-target`,
    `malformed-release-target` and `duplicate-key` are errors whatever
    `.spec-graph.json`'s `severities`, `strict`, a baseline or
    `historyPatterns` say. A project that added a release step and lowered
    one of them there now fails it: close or retarget the rows the release
    waits on and give each row a key of its own, or pass
    `--rule <rule>=warn` in the release step itself. The template's job
    runs `check` without `--release`, which reads the configuration as
    before.
  - A `slug:` in front matter that only repeats the file's name no longer
    silences `slug-read-as-number`, which warns. The template's job does
    not run `--strict`, so it warns and does not fail it.

## [0.7.0] - 2026-12-14

### Changed

- **The tools are spec-graph 0.30.0 and spec-guard 0.37.0**, pinned by the
  setup, the CI template and the fixture. Both read a record's name as
  spec-core's `records` module does, so a record can be named by a slug or
  a date. The CI job's steps are the same, and the feature specs, plans and
  tasks Spec Kit writes under `specs/NNN-name/` read as they did. For what
  else a Spec Kit project holds:
  - A file whose name opens with a date, such as
    `docs/decisions/2026-11-11-x.md`, is a document of that whole name. It
    was `ADR-2026`, so every dated record of one year was one document.
    A heading or a title that is a whole slug, `## adr-7` or
    `# adr-0007`, holds no number either. A link or citation that
    reached such a record by the number it no longer has is
    `broken-reference`, an error, so the job can fail where it passed.
  - spec-graph warns of a file left out of the graph for an id another
    already has, `duplicate-id`, and of a file whose slug name took a
    number of no known family, `slug-read-as-number`. The template's job
    does not run `--strict`, so these warn and do not fail it.
  - A `Superseded by` line reads a link in it first, so a successor named
    by a link or a record's name is read where none was, and one that names
    nothing is `broken-reference`.
  - spec-guard reads no date as a number: a dated file is no numbered
    record, and a citation of a dated record by its year is now a ghost.
    Its `cites` can name records by their files or their headings, which
    the extension's template does not configure.

## [0.6.0] - 2026-12-13

### Changed

- **The tools are spec-graph 0.29.0 and spec-guard 0.36.0**, pinned by the
  setup, the CI template and the fixture; spec-guard is the one 0.5.0
  pinned. The CI job's steps and exit codes are the same, and a project
  that configures no register and leaves the anchor mode alone sees no
  change. For what a Spec Kit project holds:
  - A row of a register the project configured in `.spec-graph.json` takes
    its phase from the term its status cell opens with, and nothing after
    it is read: a row such as
    `` done: [`x-fail-closed`](rules/x.md#x-fail-closed) `` was retired by
    the word `closed` in its slug, and is now active. A row that opens
    with no status term, `Partially accepted`, has no phase where it took
    one from a later word. A document's `**Status**` line is read whole as
    before, so the specs, plans and ADRs Spec Kit writes read as they did.
    The extension's template configures no register, so this reaches only
    a project that added one.
  - spec-graph's opt-in `"anchors": "rendered"` binds a link only to what
    GitHub and Forgejo render: a heading inside an HTML block, such as under
    a `<details>` with no blank line before it, and an `id` on an element
    the forges drop or show as text give no anchor, so a link to one is
    `broken-reference` under the mode. The extension does not turn the mode
    on, and its template, job and commands bind anchors as before.

## [0.5.0] - 2026-12-12

### Changed

- **The tools are spec-graph 0.28.0 and spec-guard 0.36.0**, pinned by the
  setup, the CI template and the fixture; spec-guard is the one 0.4.0
  pinned. The CI job's steps and exit codes are the same, and a project
  that writes no row anchor sees no change. For what a Spec Kit project
  holds:
  - A row of a register the project configured in `.spec-graph.json` can
    carry its key as an explicit anchor,
    ``| <a id="refund-limit"></a>`refund-limit` |``, and a link to that
    anchor now reaches the row, where it reached the file; the row keeps
    its key without the element. A row whose anchor is not its key is
    `mismatched-row-anchor`, a warning. The extension's template
    configures no register, so this reaches only a project that added one.
  - spec-graph's `"anchors": "rendered"`, or `--anchors rendered`, binds a
    link only to an anchor GitHub renders, so a link such as
    `spec.md#fr-001` to a requirement's `@spec-item` id, which the commands
    teach, would be `broken-reference`. It is opt-in: the extension does
    not turn it on, and its template, job and commands bind anchors as
    before.

## [0.4.0] - 2026-12-07

### Changed

- **The tools are spec-graph 0.27.0 and spec-guard 0.36.0**, pinned by the
  setup, the CI template and the fixture. The CI job's steps and exit codes
  are the same; for what a Spec Kit project holds:
  - A document whose status is `Deferred` is not in force for spec-guard:
    its directives are read and not run, as a `Draft`'s are, and
    `speckit.spec-family.guard` names it among those statuses. spec-graph
    no longer reports a deferred document's open items as orphaned.
  - Both tools read a status the same way: a bullet `* Status: superseded`,
    as MADR 2 writes it, and a later line of a `## Status` section that
    opens with `superseded`, `deprecated`, `rejected`, `archived` or
    `deferred`. An ADR whose rules ran under such a line stops running
    them; `ignoreStatus` still names the specs, so they run as before.
  - spec-guard fails a rule whose target a link leads out of the
    repository, and reads a target the disk spells in another case as
    missing on every system, not only on Linux. `spec-guard -v` prints the
    version; a script that used it for verbose output writes `--verbose`.
  - spec-graph reads a Makefile that includes another, with the files it
    includes, where it left such a Makefile alone, so a `make` command an
    agent's context file, such as `CLAUDE.md`, names and none of them
    declares is `missing-command`; an `@` import line in such a
    file that names a missing file is `missing-import`, a warning. An empty anchor, `#`, is
    the top of the document rather than a broken reference.
  - Both tools' JSON reports take the family's shape, `schemaVersion` 2 and
    `findings`: a script of the project's own that reads `--format json`
    reads the new names. The job and the commands read only the `github`
    format and the terminal's.

## [0.3.0] - 2026-11-14

### Changed

- **The tools are spec-graph 0.26.0 and spec-guard 0.35.0**, pinned by the
  setup, the CI template and the fixture. For what Spec Kit writes:
  - spec-graph no longer reads a word that numbers a part, `Phase 2` in a
    plan or a task list, as a document family, which made most of a Spec
    Kit project's findings references that do not resolve. A file a Spec
    Kit template names, such as `research.md` titled `# Phase 0 Research`,
    takes its id from its path, so the other features' `research.md` are no
    longer left out as duplicates; such a document's id changes, so record
    a spec-graph baseline again once. Every report says what the run left
    out.
  - spec-guard says what an import or layer rule could not follow by path
    rather than pass it, reads a spec saved as UTF-16, and runs a regex rule
    within a time budget.
  - Both now read Markdown up to 20 MiB, the family's limit, where
    spec-graph stopped at 4 MiB, so a large file can report findings it did
    not.

## [0.2.0] - 2026-11-12

### Changed

- **A spec's status is not read.** Spec Kit writes every spec
  `**Status**: Draft` and never changes the line, so spec-guard ran none of a
  spec's directives and counted no `Implemented` requirement's test. Both
  configuration templates now name the specs in `ignoreStatus`,
  `["specs/**/spec.md"]`, which spec-guard 0.34.0 and spec-graph 0.25.0 read
  the same way: those documents are read with no status, as in force. Any
  other document's status is still read. The setup no longer asks the user to
  set a built feature's status to `Accepted`, and `speckit.spec-family.guard`
  says how to add the key to a setup made before it.
- **`checklists` is off by default.** Spec Kit's `implement` ticks each task
  it finishes without citing a requirement or naming a commit, so the first CI
  run was red on every ticked task. `templates/spec-graph.json` leaves the key
  out; `speckit.spec-family.ci` and the README give the line that turns it on
  once the tasks cite their evidence.
- **The tools are spec-graph 0.25.0 and spec-guard 0.34.0**, pinned by the
  setup, the CI template and the fixture. spec-guard's hint under
  `unevidenced-claim` now writes the project's own test prefix, so
  `speckit.spec-family.guard` no longer warns that it does not.
- **The fixture** leaves both specs `**Status**: Draft`, as Spec Kit does, and
  turns `checklists` on. `scripts/check-fixture.mjs` checks eight changed
  copies: the spec in draft now fails only without `ignoreStatus`, and a task
  that cites nothing passes under the template's own `.spec-graph.json`.

## [0.1.0] - 2026-11-11

### Added

- **Commands.** `speckit.spec-family.graph` runs `spec-graph check` over what
  Spec Kit writes and explains each finding; `speckit.spec-family.guard` runs
  `spec-guard` and `spec-guard claims`, and helps write a directive under a
  principle of the constitution; `speckit.spec-family.ci` installs both tools
  pinned, writes their configuration and adds the CI job.
- **Hooks.** After `tasks`, an optional `spec-graph` check; after
  `implement`, optional `spec-guard` and `spec-graph` checks.
- **Templates.** A GitHub Actions job, and the `.spec-graph.json` and
  `.spec-guard.json` a Spec Kit project needs, for spec-graph 0.24.1 and
  spec-guard 0.33.1.
- **A fixture.** A small Spec Kit project the job passes over, and seven
  copies of it broken one way each that the job fails, checked by
  `scripts/check-fixture.mjs`.
- **Installed by Spec Kit in CI.** `specify` 1.4.0, installed on the runner,
  makes a project and installs the extension into it from a release-shaped
  archive by URL and from the checkout with `--dev`; the job fails unless the
  copy, the commands, the templates and the hooks land where Spec Kit puts
  them, and unless every check the commands run passes in that project.
- **Releases.** A `v<version>` tag on `main` whose version and dated
  CHANGELOG section agree with `extension.yml` makes the GitHub release, with
  that section as its notes, once Spec Kit's CLI has installed the extension
  from the tag's own archive URL and the same checks have passed on it.
