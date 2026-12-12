---
name: conventional-commits
description: Format commit messages, branch names, PR titles and issue titles to the Conventional Commits 1.0.0 spec. Use BEFORE naming any commit, branch, PR or issue (with git, but, gh or any VCS CLI), or when another skill needs a spec-compliant commit message.
---

# Conventional Commits

Every commit, branch, PR, and issue you name follows the Conventional Commits 1.0.0 spec exactly, in American English. Two rules override anything else: each commit is **atomic** (one logical change), and you **verify** the message against the spec and the actual diff before it lands.

Keep tool-generated messages (`Merge branch ...`, `Merge pull request ...`, `Revert ...`) as they are: tools filter on those prefixes.

## The format

```
<type>[optional scope][optional !]: <description>

[optional body]

[optional footer(s)]
```

**Types** — pick the one that matches what the diff _actually does_:

| type        | use for                                                         | SemVer |
| ----------- | --------------------------------------------------------------- | ------ |
| `feat`      | a new feature in system functionality                           | MINOR  |
| `fix`       | a bug fix in system functionality                               | PATCH  |
| `docs`      | documentation only                                              | —      |
| `style`     | whitespace, formatting, semicolons; never CSS or visual changes | —      |
| `refactor`  | code change that neither fixes a bug nor adds a feature         | —      |
| `perf`      | a performance improvement                                       | —      |
| `test`      | adding or correcting tests                                      | —      |
| `build`     | build system or dependencies                                    | —      |
| `ci`        | CI configuration                                                | —      |
| `chore`     | anything else with no production-code effect                    | —      |
| `wayfinder` | a wayfinder map ticket/issue                                    | —      |
| `spec`      | a spec (e.g. from a wayfinder map via `/to-spec`)               | —      |

### Choosing the type

`feat` and `fix` are for system functionality: behavior that users of the system or its consumers see. A change to codebase internals takes the type of the area it touches, even when it adds or repairs something there: a new dev script or lint rule is `chore`, a broken bundler config is `build`, a failing pipeline is `ci`, a flaky test is `test`.

CSS, Tailwind classes, and other visual changes are code, never `style`: use `feat` for a new look, `fix` for a visual bug, and `refactor` for restructured styles with no visible change.

A wayfinder map ticket/issue is always `wayfinder`, and a spec is always `spec` — the artifact decides the type, overriding what the change itself does (`feat`, `fix`, etc.).

**Subject-line rules:** the **subject** is the whole first line, `<type>[scope][!]: <description>`; the **description** is the part after the colon.

- `type` is required, lowercase, from the table above.
- `scope` is optional: a noun in parentheses naming the affected section — `fix(parser):`.
- `!` immediately before the colon marks a breaking change (MAJOR) — `feat(api)!:`.
- Exactly one colon and one space, then the description.
- `description`: a concise, imperative summary on the same line as the type, **led by substance**.

**Description verbs:**
Keep a verb only if it names a specific operation a reviewer would see in the diff (rename, remove, cache, retry, validate, split, deprecate, revert, bump, debounce, ...).

Drop the verb when:

- it's a light verb with little meaning of its own (make, do, handle, carry, use, perform, deal with, ...)
- it repeats the type prefix (feat → add/implement/introduce/support/...; fix → fix/resolve/correct/...)

Verb test: delete the verb. If the description still says the same thing, leave it out.

- ❌ feat(web): carry the search date range as one ISO 8601 interval
- ✅ feat(web): search date range as ISO 8601 interval
- ❌ fix(api): handle timeout errors
- ✅ fix(api): retry on timeout errors
- ✅ refactor(core): remove legacy date parser   ← "remove" stays: deleting it changes the meaning
- ❌ refactor(seeder): give duty-plan departments unique shifts
- ✅ refactor(seeder): unique shifts per duty-plan department

**Description articles:**
Write the description in headline style: no articles (a, an, the) anywhere, least of all as the first word. An article in front of the description reads as the start of a sentence, not a summary.

Article test: delete every "a", "an" and "the". If the description still says the same thing, leave them out.

- ❌ test(portal): a name is taken across groups
- ✅ test(portal): name taken across groups
- ❌ test(portal): a replacing upload sets a new upload time
- ✅ test(portal): replacing upload sets new upload time

**Body & footers** (only when the change needs them):

- Body: one blank line after the subject, then free-form paragraphs.
- Footers: one blank line after the body. Each footer is `Token: value` or `Token #value`. The token replaces spaces with `-` (e.g. `Reviewed-by`, `Refs`), **except** `BREAKING CHANGE`.
- Breaking change: either `!` in the prefix, or a footer `BREAKING CHANGE: <what breaks and how to migrate>` — the token must be uppercase (`BREAKING-CHANGE` is synonymous).

## Common presets

Reach for these exact messages when the diff matches — they keep recurring commits consistent:

- **`style: lint`** — the commit contains _only_ linting/formatting changes (no change to code meaning).
- **`build(deps): upgrade deps`** — a broad dependency update touching multiple packages.
- **`build(deps): upgrade <package>`** — a dependency update scoped to one package, e.g. `build(deps): upgrade vitest`.

A preset applies only when the staged diff is genuinely just that change; if anything else is bundled in, split it out (see step 2 below) rather than stretching the preset.

## Making a commit

Use the VCS tool the session works with (`git`, `but`, ...); its skill covers the staging and commit mechanics.

1. **Survey the whole diff**, staged and unstaged. Done when you can name each hunk's intent in one phrase.

2. **Split into atomic commits.** Group the hunks by intent so each planned commit is a _single_ type + scope + intent. A diff that mixes features, fixes, refactors, or unrelated scopes is **not** atomic — plan one commit per unit. Done when every hunk is assigned to exactly one planned commit and each planned commit is one type/scope/intent.

3. **Select and draft, one commit at a time.** Select only that commit's hunks, then draft its message in the format above.

4. **Verify** (below) before committing. Commit only once every check passes.

5. **Commit** with the verified message, then return to step 3 for the next planned commit.

## Verify

The feedback run. Re-read the drafted message against both the spec and the _selected_ diff. Every item must pass; if one fails, revise the message (or re-split the commit) and run the checklist again.

- **Format**: matches `<type>[scope][!]: <description>` — lowercase type from the table, one colon + one space.
- **Type**: the type describes what the selected diff does, per _Choosing the type_.
- **Atomic**: the selected diff is one logical change; nothing unrelated is bundled in.
- **Description**: imperative, concise, true to the change, and passes the verb test and the article test.
- **Body/footers** (if any): blank-line separated; footer tokens well-formed; any breaking change flagged with `!` or an uppercase `BREAKING CHANGE:` footer.
- **Authorship**: matches the Authorship section below.

## Branches, PRs, and issues

The same `type` vocabulary and the subject-line rules apply, and each is verified the same way:

- **Branch**: `<type>/<kebab-case-summary>` — `feat/user-export`, `fix/parser-crash`.
- **PR title**: an exact Conventional Commits subject line (`<type>[scope][!]: <description>`), because it becomes the squash-merge commit.
- **Issue title**: `<type>[scope]: <description>` naming the desired change or the bug.

## Authorship

Add exactly the attribution footer the harness or user instructions specify, as the last line of the message.

## Multi-line messages

When committing from a shell, pass each paragraph as a separate `-m` argument; `git commit` and `but commit` both join them with blank lines. Ordinary quoted `\n` remains literal text.

```sh
git commit \
  -m 'type(scope): summary' \
  -m 'Body paragraph.' \
  -m 'Closes #123'
```

For exact formatting, use `git commit -F <message-file>` with real line breaks.

Before pushing, verify:

```sh
git show -s --format=%B HEAD | sed -n l
```

Completion criterion: every intended line appears separately, with no literal `\n`.
