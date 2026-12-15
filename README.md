# porkbun-cli (archived)

This unofficial project is no longer maintained. The planned npm release was cancelled. There will be no further releases or security updates.

Porkbun now maintains both interfaces this project was designed to support:

- **For scripts and terminal use:** [Porkbun CLI](https://github.com/oborseth/Porkbun-CLI) (`@porkbunllc/cli`).
- **For agents that support MCP:** [Porkbun MCP server](https://github.com/oborseth/Porkbun-MCP).

Do not install the unscoped `porkbun-cli` package expecting it to be this project. The official CLI also uses the `porkbun` executable name, but it is not a drop-in replacement. Check which executable your scripts resolve, review command flags and output formats, and test with sandbox credentials before making changes.

The source remains available for historical reference. See [Lessons from building an agent-facing CLI](docs/LESSONS.md) for design and testing practices worth reusing.
