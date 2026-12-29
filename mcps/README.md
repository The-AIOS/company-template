# MCPS — {Company}-specific MCP servers

> Optional. When someone runs `/aios:company --sync {your-company}`, what you put here lands at `mcps/{your-company}/` in their AIOS vault. With only this README in the folder, nothing is sent, and that's fine: most companies share context alone.

## What goes here

Connectors to your own systems, such as a CRM or billing: one folder each, `{name}-mcp/`, with its code, a `requirements.txt` or `package.json`, and a README.

## They arrive disconnected

A sync copies the folder and stops there. Each person connects it on their own computer, with their own account:

1. Install what it needs, as its README says.
2. `claude mcp add {name} --scope user -- {command}`
3. Start a new session, and check it with `claude mcp list`.

**Never put a key or a token in this repo.** Each README says which one is needed and where each person gets theirs.

The framework's own connectors live in `mcps/*-mcp/`. If yours already exists there, use that one.


## See also

- The `/aios:company` command and [`EXTENSION-MAP.md`](https://github.com/The-AIOS/aios/blob/main/EXTENSION-MAP.md) in [The-AIOS/aios](https://github.com/The-AIOS/aios), which has every kind of extension in one table
