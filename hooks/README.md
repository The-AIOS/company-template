# HOOKS — {Company}-specific hooks

> Optional. When someone runs `/aios:company --sync {your-company}`, what you put here lands at `hooks/{your-company}/` in their AIOS vault. With only this README in the folder, nothing is sent, and that's fine: most companies share context alone.

## What goes here

Scripts Claude Code runs at a moment you choose: when a session starts, before a tool is used, when a prompt is sent. For example, `acme-start.py`, which adds this week's priorities to each new session.

## They arrive switched off

A sync copies the file and stops there. A hook runs by itself on someone's computer, so each person decides to switch it on: they add it to `~/.claude/settings.json`, pointing at `~/aios/hooks/{your-company}/{file}`. For each hook, write here:

- what it does, in one sentence, and what it reads
- the exact lines to add, and how to take them out

## Naming

Any name works, since the folder already says whose it is. The framework's own hooks live in `hooks/`, grouped by what they're for (`hooks/context/`, `hooks/vault/`, `hooks/pipeline/`…).


## See also

- The `/aios:company` command and [`EXTENSION-MAP.md`](https://github.com/The-AIOS/aios/blob/main/EXTENSION-MAP.md) in [The-AIOS/aios](https://github.com/The-AIOS/aios), which has every kind of extension in one table
