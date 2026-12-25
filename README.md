# My-Agent-Setup

Codex configuration and seven reusable skills. The repository mirrors the contents of a Codex configuration directory.

For a project, copy `config.toml` and `hooks.json` into `.codex/` and copy `skills/` into `.agents/skills/`. For personal use, copy all three into `~/.codex/`. Merge existing files first to preserve local settings. Review the SessionStart hook before enabling it. It runs `gh-axi` with a ten-second timeout and requires that executable on PATH.

Use `$update-setup status` from a configured project to compare with main. Pull and push mirror the project skills directory. Keep credentials, local environments, and project-specific AGENTS.md instructions outside this repository. Model selection uses the user's Codex defaults.
