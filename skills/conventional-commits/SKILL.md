---
name: conventional-commits
description: Format commit messages, branch names, PR titles and issue titles to the Conventional Commits 1.0.0 spec. Use BEFORE naming any commit, branch, PR or issue (with git, but, gh or any VCS CLI), or when another skill needs a spec-compliant commit message.
---

# Conventional Commits

Every commit, branch, PR, and issue you name follows the Conventional Commits 1.0.0 spec exactly, in American English. Two rules override anything else: each commit is **atomic** (one logical change), and you **verify** the message against the spec and the actual diff before it lands.

Keep the subject of tool-generated messages (`Merge branch ...`, `Merge pull request ...`, `Revert ...`) exactly as the tool wrote it: tools filter on those prefixes. The message still gets the attribution footer (see _Authorship_).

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
| `docs`      | documentation only: text people read about the system           | —      |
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

A removed or changed behavior that users see is `feat`; when it breaks consumers, flag it as a breaking change (see _Body & footers_). Text the system runs is system functionality, not `docs`: a change to a prompt or skill file that agents follow is `feat` or `fix`.

CSS, Tailwind classes, and other visual changes are code, never `style`: use `feat` for a new look, `fix` for a visual bug, and `refactor` for restructured styles with no visible change.

Code comments are documentation: adding, rewording or removing them is `docs`, even inside a source file.

A wayfinder map ticket/issue is always `wayfinder`, and a spec is always `spec` — the artifact decides the type, overriding what the change itself does (`feat`, `fix`, etc.).

**Subject-line rules:** the **subject** is the whole first line, `<type>[scope][!]: <description>`; the **description** is the part after the colon.

- `type` is required, lowercase, from the table above.
- `scope` is optional: a noun in parentheses naming the folder or package the change touches — `fix(api):`, `feat(web):`. Omit it when the change spans several of them.
- `!` immediately before the colon marks a breaking change (MAJOR) — `feat(api)!:`.
- After type, scope and `!`: one colon and one space, then the description. Colons inside the description are fine (`db:reset`).
- `description`: a concise headline, **led by substance**: a noun phrase, a short statement (a new test states the behavior it checks), or an imperative verb that passes the verb test. A `fix` description names the solution (`fix(api): retry on timeout errors`). Where the bug says more than the solution, name the bug in past tense, so it cannot read as the new behavior (`fix(web): pay button overlapped footer on mobile`).

**Description verbs:**
Verb test: delete the verb. If the description still says the same thing, leave it out, and rephrase the rest as a noun phrase where it no longer reads (`switch retry test to fake timers` → `fake timers in retry test`).

Verbs that pass name a specific operation a reviewer would see in the diff, where the operation itself is the news (rename, remove, cache, retry, validate, split, deprecate, revert, debounce, ...). Verbs that fail are light verbs (make, do, handle, carry, use, perform, deal with, ...) and verbs that only say something now exists or works, whatever the type (add, implement, introduce, support, enable, fix, resolve, correct, ...). Both lists are examples; for any other verb, the test decides.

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

- Body: one blank line after the subject, then free-form paragraphs in normal prose; the headline rules cover the description only.
- Footers: one blank line after the body, or after the subject when there is no body. All footers form one block, one per line, with no blank line between them: git reads only the last paragraph as trailers. Write each footer as `Token: value` with a hyphenated token (`Reviewed-by: …`, `Refs: #7`, `Closes: #42`); GitHub reads `Closes: #42` the same as `Closes #42`. A single `Token #value` line or `BREAKING CHANGE` with a space makes git ignore the whole block, attribution included. Order: `BREAKING-CHANGE` first, attribution last.
- Breaking change: a change breaks consumers when a consumer that worked before can fail or misbehave without changing its own code. Flag it with `!` in the prefix and a footer `BREAKING-CHANGE: <what breaks and how to migrate>`. The token is uppercase; the spec treats it as a synonym of `BREAKING CHANGE`.

## Common presets

Reach for these exact messages when the diff matches — they keep recurring commits consistent:

- **`style: lint`** — the commit contains _only_ changes a linter or formatter made to code (no change to code meaning). A change to the lint configuration itself is `chore`.
- **`build(deps): upgrade deps`** — a broad dependency update touching multiple packages.
- **`build(deps): upgrade <package>`** — a dependency update scoped to one package, e.g. `build(deps): upgrade vitest`.

Presets are fixed text that the verb test does not rewrite. A preset applies only when the selected diff is genuinely just that change; if anything else is bundled in, split it out (see step 2 below) rather than stretching the preset.

## Making a commit

Use the VCS tool the session works with (`git`, `but`, ...); its skill covers the staging and commit mechanics.

1. **Survey the whole diff**: every uncommitted change. Done when you can name each hunk's intent in one phrase.

2. **Split into atomic commits.** Group the hunks by intent so each planned commit is a _single_ type + scope + intent. A diff that mixes features, fixes, refactors, or unrelated intents is **not** atomic — plan one commit per unit. One intent that spans several areas (a rename across the codebase) stays one commit. Done when every hunk is assigned to exactly one planned commit and each planned commit is one type/scope/intent.

3. **Select and draft, one commit at a time.** Select only that commit's hunks, then draft its message in the format above.

4. **Verify** (below) before committing. Commit only once every check passes.

5. **Commit** with the verified message, then return to step 3 for the next planned commit.

## Verify

The feedback run. Re-read the drafted message against both the spec and the _selected_ diff. Every item must pass; if one fails, revise the message (or re-split the commit) and run the checklist again. A tool-generated message (see the top of this skill) is checked only for Body/footers and Authorship.

- **Format**: matches `<type>[scope][!]: <description>` — lowercase type from the table, one colon + one space after it.
- **Type**: before the commit command, write one line: `<what the selected diff does, in plain words> → <type>, per <table row or rule>`. Name the diff's effect first; a type chosen before that line is a guess.
- **Atomic**: the selected diff is one logical change; nothing unrelated is bundled in.
- **Description**: a concise headline, true to the change, that passes the verb test and the article test.
- **Body/footers** (if any): a blank line before the body and before the footer block; all footers in that one block; footer tokens well-formed; any breaking change flagged with `!` and a `BREAKING-CHANGE:` footer.
- **Authorship**: matches the Authorship section below.

## Branches, PRs, and issues

The same `type` vocabulary applies, and each is verified the same way:

- **Branch**: `<type>/<kebab-case-summary>`, with no scope or `!`; the summary passes the verb test and the article test — `feat/user-export`, `fix/parser-crash`.
- **PR title**: an exact Conventional Commits subject line (`<type>[scope][!]: <description>`), because it becomes the squash-merge commit.
- **Issue title**: `<type>[scope]: <description>`. For a bug, the description names the bug in present tense, as it still exists (`fix(web): login button unresponsive in Safari`); otherwise it names the desired change.

## Authorship

Add exactly the attribution footer the harness or user instructions specify, as the last line of the message.

## Multi-line messages

When committing from a shell, pass each paragraph as a separate `-m` argument; `git commit` and `but commit` both join them with blank lines. Ordinary quoted `\n` remains literal text. The footer block is one paragraph: pass all footers in one `-m`, with real line breaks inside the quotes.

```sh
git commit \
  -m 'type(scope): summary' \
  -m 'Body paragraph.' \
  -m 'Closes: #123
<attribution footer>'
```

For exact formatting, use `git commit -F <message-file>` with real line breaks.

Before pushing, verify:

```sh
git show -s --format=%B HEAD | sed -n l
```

Completion criterion: every intended line appears separately, with no literal `\n`, and all footers sit in one block at the end.
