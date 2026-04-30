# agent-readme-skill

[![CI](https://github.com/cosgroveb/agent-readme-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/cosgroveb/agent-readme-skill/actions/workflows/ci.yml)

Claude Code plugin for README files that verify repo facts, get users to a first run, and push detail into the right docs.

## Install

```
/plugin marketplace add cosgroveb/agent-readme-skill
/plugin install agent-readme-skill@agent-readme-skill
/reload-plugins
```

## Usage

Invoke directly:

```
/agent-readme-skill:agent-readme-skill
```

Or describe what you need and the skill picks up from context:

```
Rewrite this README so a new user can run the tool in a minute
```

```
Review README.md for install path, license, and quick start problems
```

```
Draft a README for this CLI and link the full flag reference instead of dumping it inline
```

The skill reads repo facts first: package metadata, docs, examples, license, build files, and release artifacts. It treats unverified README claims as bugs.

## Project layout

Source of truth is `skills/`. Reference docs live inside the skill directory at `skills/agent-readme-skill/doc/`.

`make dist` builds to `dist/claude-plugin/` (Claude Code plugin bundle) and `dist/agents/` (.agents skill bundle). CI owns `dist/`; do not edit it by hand.

For skill behavior, edit `skills/**` and `.claude-plugin/**`. Leave `dist/**` to CI.

## License

[Apache License 2.0](LICENSE)
