# spec-writer

Two skills for Claude Code, delivered as one package:

- `spec-writer` writes requirement specifications under `docs/reference/` in
  ASD-STE100, with EARS triggers and RFC 2119 obligation words, and checks each
  file with the `ste-check` tool that it holds.
- `spec-extractor` reads the code of a module and writes its behavior as
  requirements under `docs/reference/`, through `spec-writer`. It files the
  gaps it finds as GitHub issues.

## Contents

- `skills/spec-writer/SKILL.md` — the spec-writer skill.
- `skills/spec-extractor/SKILL.md` — the spec-extractor skill.
- `skills/spec-writer/tools/ste/ste-check` — the ASD-STE100 checker. It reads `wordset.json`
  next to it and `<workspace>/docs/project-terms.txt`.
- `skills/spec-writer/tools/ste/test_ste_check.py` — the tests of the checker.

## Reasons of spec-extractor

- It writes through `spec-writer`, so a file that the code gives and a file
  that a person writes have one shape, one set of identifiers, and one check.
  `spec-writer` holds that shape; `spec-extractor` holds the research and the
  gaps.
- It keeps a requirement that the code does differently and files a `drift`
  gap. A requirement of `docs/reference/` leads the code, so the code changes
  to match it after a person decides.
- It copies each name that a user, the model, or an outside program reads
  into a code span and finds it in the source, so the requirement and the
  application use one name.
- It writes each gap the moment it finds it, so a long research loses no gap.
- It shows the issues and waits for approval before it files them, because an
  issue on GitHub is public and costs a person time to triage.

## Install

Each release holds `spec-writer.tar.gz` with both skills. Each `SKILL.md` names the source
repository and the version of the release (`metadata.source`,
`metadata.version`); the release workflow writes the version from the tag.

```sh
gh release download --repo dsl400/spec-writer --pattern spec-writer.tar.gz -O - | tar -xz -C ~/.claude/skills
```

Or from the source:

```sh
git clone git@github.com:dsl400/spec-writer.git
ln -s "$PWD/spec-writer/skills/spec-writer" ~/.claude/skills/spec-writer
ln -s "$PWD/spec-writer/skills/spec-extractor" ~/.claude/skills/spec-extractor
```

For one project only, link both into `<project>/.claude/skills/`.

## Test

```sh
python3 -m pytest skills/spec-writer/tools/ste
```
