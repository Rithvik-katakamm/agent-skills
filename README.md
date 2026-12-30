# Agent skills

Skills I use with coding agents. Each folder is one skill: a `SKILL.md` file that the agent reads, plus any templates.

| Skill | What it is for |
|---|---|
| [layered-docs](layered-docs/SKILL.md) | Keep a project's docs sorted by layer (taste, ui, ux, product, backend, infra, ai) and by component, so you can understand and tune any part without reading the code |

## Use one

In Claude Code, install it as a plugin:

    /plugin marketplace add Rithvik-katakamm/agent-skills
    /plugin install layered-docs@rithvik-agent-skills

Or copy the folder into `~/.claude/skills/` (every project) or a project's `.claude/skills/`.

I wrote these for myself, so they call the reader "Rithvik" and "he". Put your own name there.

## License

[MIT](LICENSE). You can use, change and share these skills if you keep the notice.
