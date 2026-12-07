# automation-skills

Autonomous design-build-test pipelines.

Part of a set split out of [gherlein-bare-skills](https://github.com/gherlein/gherlein-bare-skills). Sibling repos: go-skills, rust-skills, quality-skills, workflow-skills, repo-skills, design-skills, automation-skills.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop. Use at your own risk, fork freely.

## Skills

| Skill | Description |
|---|---|
| `build-autonomous` | Conducts a complete design-build-test cycle by running the superpowers pipeline (brainstorming -> writing-plans -> subagent-driven-development -> finishing-a-development-branch) and layering gherlein rigor on top -- security-rules, the test-as-guardrails edge matrix, api-canary, and a 3-way final review. |

## Install

Each skill is a folder with a `SKILL.md`. Copy a folder into your agent's skills directory (e.g. `~/.claude/skills`), or add this repo as a store for [sm](https://github.com/gherlein/sm) and run `sm sync`.

Some skills refer to skills in the sibling repos by name; they work best installed together. Read a skill before installing it -- several assume a Makefile in every project and Debian/Ubuntu.

## Credits

`build-autonomous` is built on [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT), which it requires. See [NOTICE.md](NOTICE.md).

## License

MIT unless a skill's folder states otherwise. See [LICENSE](LICENSE). Third-party portions keep their original licenses; see [NOTICE.md](NOTICE.md).
