---
name: spec-extractor
description: Use when the user asks to extract or update the specifications (specificații) of a module from the existing code into docs/reference/, and to file the application gaps found on the way as GitHub issues.
user-invocable: true
metadata:
  source: https://github.com/dsl400/spec-writer
  version: 0.1.0
---

# Spec Extractor

Read the code to learn what the application does today. Write that behavior
as requirements, through the `spec-writer` skill, which comes in the same
package. The `spec-writer` skill holds the shape of a file, the requirement
item, the identifiers, the index, and the check. This skill holds the
research and the gaps.

`<workspace>` is the root of the project that holds `docs/`.

## Input

A module of the application (`permissions`, `chat`) or a file of
`docs/reference/` (`13-permissions.md`). With no input, compare
`docs/reference/README.md` against the modules of the code and propose the
next module that has no specification.

## Where to learn the behavior

- The entry points, the commands, and the routes give the behaviors of the
  module.
- The handlers, the services, and the stores give the triggers, the values,
  the limits, the errors, the results, and the code actor of each behavior.
- The settings, the tool definitions, and the UI templates give the names
  that a user, the model, or an outside program reads or writes. Copy each of
  those names word for word into a code span (`pythonTmpCleanupMs`).
- The tests give the verification part of the file.

## The requirement of a behavior

A requirement states the behavior that the code has today, with its code
actor in the form of "Name the behavior" of the `spec-writer` skill.

| Judgment | Fact |
|---|---|
| The gate wrongly asks for each domain. | WHEN a tool requests an address on the network, (`PermissionGate.check`) must ask for the domain of that address. |
| The user should be able to edit a rule. | (a requirement for what exists; the gap goes to the gaps file) |

- IF the module has a specification, THEN compare each requirement with the
  code. A requirement that the code does stays as it is. A requirement that
  the code does differently stays as it is, and the difference goes to the
  gaps file with the identifier of the requirement.
- IF the code does a behavior that no requirement states, THEN add a
  requirement for it, with the next free identifier of the file.

## Gaps

When the research shows a defect or a missing function, the requirement
states what the code does and the gap goes to
`<workspace>/reports/application-gaps/<module>-gaps.md`. `<module>` is the
subject of the specification file: `permissions` for `13-permissions.md`.

| Category | When | Labels |
|---|---|---|
| `drift` | The code does a behavior differently from its requirement in `docs/reference/` | `type:bug` `class:minor-bug`, or `class:major-bug` when it blocks a core flow or corrupts data |
| `broken` | The code does not do what it offers: a command with no handler, an error that never shows, a setting that no code reads | `type:bug` `class:minor-bug`, or `class:major-bug` when it blocks a core flow or corrupts data |
| `mismatch` | Two parts of the application apply different rules to the same input | `type:bug` `class:minor-bug` |
| `missing` | A function that a user of the module needs is absent | `type:feature` `class:feature` |
| `ux` | A wrong label, a typo, a message that does not tell the user what to do | `type:bug` `class:aesthetic` |

```markdown
# Permissions gaps

## G1. The gate accepts a domain that a deny rule names
- Category: drift
- Requirement: PRM-08
- Evidence: `src/permissions/gate.ts:48`, `src/shell/net.ts:31`
- Facts: The rule `D net://example.com` is in the settings. The shell sends the request to `example.com`.
- Issue: —
```

- Add each gap the moment you find it. The code stays as it is.
- A gap keeps its `G` number. A new gap gets the next free number of the file.
- A gap that is already in the file gets a new `Requirement` or `Evidence` line.
- A gap that the code no longer has gets `Status: closed`; the entry stays.

## File the gaps

One GitHub issue holds the open gaps of one category in one module. The
repository is the `origin` of the workspace (`gh repo view --json nameWithOwner`).

- Title: `[<Module>] <Category> gaps: <short scope>`.
- Body: one checklist item for each gap, `- [ ] G<n>. <title>`, then its
  `Requirement`, `Evidence`, and `Facts` lines, indented.
- Labels: `mod:<module>`, the labels of the category, `status:untested`,
  `test:none`. A `drift` or `broken` issue takes the highest class of its gaps.
- An open issue for the same module and category gets the new gaps as a
  comment (`gh issue comment`).

## Flow

```lnl
START:
  ASK   does the message approve the issues that an earlier turn showed?
  JUMP  FILE IF yes
  DO    read the entry points, handlers, services, settings, and tests of the module
  DO    add each gap to reports/application-gaps/<module>-gaps.md the moment you find it
  DO    write the requirements of the behaviors through the spec-writer skill, to the end of its flow
NAMES:
  DO    search the source for each name in a code span, and correct each one the search does not find
  ASK   is a gap open with Issue: — ?
  JUMP  REVIEW IF no
  STOP  show the groups of gaps, the title of each issue, and its G numbers, and ask the human to approve the issues IF yes
FILE:
  DO    create or comment each issue and write its number in the Issue line of each gap
  JUMP  REVIEW
REVIEW:
  CHECK each requirement states what the code does today, with its code actor in the form of the spec-writer skill
  CHECK each requirement that the code does differently stays as it is and has a drift gap
  CHECK each name in a code span is found in the source
  CHECK each gap has a category, evidence with file:line, and facts
  CHECK the spec-writer skill reached its REPLY on each file written
REPLY:
  SAY   the files written, the identifiers added, the new gaps of each category, and each issue with its number and URL
  END
```
