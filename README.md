# beautifulsoup4-consistency

[![skills.sh](https://skills.sh/b/guidogl/beautifulsoup4-consistency)](https://skills.sh/guidogl/beautifulsoup4-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![bs4](https://img.shields.io/badge/BeautifulSoup-4.12%2B-554488)](https://www.crummy.com/software/BeautifulSoup/)

An agent skill that makes generated beautifulsoup4 code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

BeautifulSoup is stable, but generated code omits the parser argument (different machines silently build different trees), mixes `select()` and `find_all` styles arbitrarily, and chains off `find()` results that can be None. This skill pins the canonical idioms — explicit parser, one query style per purpose, `.get_text()` vs `.string` discipline — and catalogs the traps that silently extract wrong text.

## Install

**skills.sh**

```bash
npx skills add guidogl/beautifulsoup4-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/beautifulsoup4-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/beautifulsoup4-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
