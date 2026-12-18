# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Use GitHub's private vulnerability reporting instead:
repository **Security** tab → **Report a vulnerability**.

We will acknowledge the report and work on a fix before any public disclosure.

## Scope notes

- NEXA programs run with the full permissions of the user running them. File builtins (`save_text` / `load_text`) are not sandboxed — only run `.nexa` code you trust, like any other program.
- Package dependencies are pinned by full commit SHA in the lockfile. Review dependency code before building, as with any ecosystem.
