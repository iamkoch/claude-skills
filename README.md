# Claude skills

A personal library of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills).

## Layout

Each skill has its own folder under `skills/`, with a `SKILL.md` file at its root:

```
skills/
  <skill-name>/
    SKILL.md
    ...supporting files
```

## Installation

Claude Code loads personal skills from `~/.claude/skills/`. To use a skill from this repository, link its folder there:

```sh
ln -s "$PWD/skills/<skill-name>" ~/.claude/skills/<skill-name>
```

To link every skill at once:

```sh
for d in skills/*/; do ln -s "$PWD/$d" ~/.claude/skills/; done
```
