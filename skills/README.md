# SKILLS — {Company}-specific skills

> Optional. When someone runs `/aios:company --sync {your-company}`, what you put here lands at `skills/{your-company}/` in their AIOS vault. With only this README in the folder, nothing is sent, and that's fine: most companies share context alone.

## What goes here

One folder per skill, with a `SKILL.md` inside: `skills/acme-proposal/SKILL.md`. Its `description` says when Claude should use it, and that line is what makes it work.

They're ready in the next session: `/aios:company --sync` registers them when a skill changed.

## Naming

Start the name with your company, as in `acme-proposal`. All skills share one list on each computer, so a plain `proposal` can clash with another one.


## See also

- The `/aios:company` command and [`EXTENSION-MAP.md`](https://github.com/The-AIOS/aios/blob/main/EXTENSION-MAP.md) in [The-AIOS/aios](https://github.com/The-AIOS/aios), which has every kind of extension in one table
