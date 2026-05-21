# Security Policy

## Scope

CodeGraph runs **entirely on your machine**. It indexes local repositories, stores data under `.codegraph/`, and exposes tools over MCP stdio to your editor or agent. There is no hosted multi-tenant service and no remote authentication layer in this project.

Report security issues that affect **local confidentiality, integrity, or availability** when CodeGraph is used as documented.

## Supported versions

Security fixes are applied to the latest release on [npm](https://www.npmjs.com/package/@colbymchenry/codegraph) and the `main` branch on GitHub.

## Reporting a vulnerability

1. **Do not** open a public GitHub issue for undisclosed vulnerabilities.
2. Email the maintainer via the contact on the [GitHub profile](https://github.com/colbymchenry) or open a **private** security advisory on the repository if enabled.
3. Include: affected version, platform (OS/Node version), reproduction steps, and impact.

We aim to acknowledge reports within 7 days and provide a fix or mitigation timeline when confirmed.

## Threat model (summary)

| Asset | Risk |
|-------|------|
| Source code on disk | Indexing and MCP tools read files under a declared project root |
| `.codegraph/` SQLite DB | Local graph storage; concurrent CLI/MCP/indexing can contend on the DB file |
| Agent MCP configs | Installer writes MCP entries and instruction snippets to user/project config dirs |

**Out of scope:** compromise of the host OS, malicious `npm`/`git` binaries on `PATH`, or a fully malicious MCP client that ignores tool errors (treat the client as trusted for invocation, untrusted for arguments).

## Hardening measures

- **Project roots:** Sensitive system paths and common home secrets dirs (`.ssh`, `.aws`, etc.) are rejected at CLI, API, and MCP entry points.
- **File reads:** Paths are validated with realpath-aware checks to block traversal and symlink escapes outside the project root.
- **MCP:** Tool arguments are type-checked; output is truncated; cross-project instances are cache-bounded; tool execution is serialized to reduce SQLite lock errors.
- **Subprocess:** Git integration uses `execFileSync` with a fixed `git` argv (no shell).

## Dependency updates

Run `npm audit` in a checkout before release. Report supply-chain issues with the same contact as above.
