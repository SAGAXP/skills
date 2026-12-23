# SAii skills

Public agent skills for SAii. This repository is the source of truth for the
skills that AI agents install to work with SAii.

## Available skills

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `saii` | [`skills/saii/SKILL.md`](skills/saii/SKILL.md) | Connect to the SAii MCP server and use its tools safely |

## Install — tell your agent

Copy this prompt into your agent (or use the **Tell your agent** card in the
SAii composer, which also includes your workspace MCP URL):

> Read https://github.com/sagaxp-saii/skills and add the SAii skill.

You do not need to clone anything or run shell commands yourself. Your agent
reads this README and follows the instructions for agents below.

## For agents

When the user asks you to install the SAii skill from this repository, follow
these steps yourself. Do not ask the user to run them.

**Reply in the user's language.** The install prompt and this repository are
written in English, but the user may be speaking another language in the
session (French, Spanish, etc.). Read the user's messages and reply in their
conversation language; do not switch to English by default. Files you write
(the skill copy) stay in English.

1. **Find your skills directory.** Most harnesses use the shared convention
   `~/.agents/skills/<name>/SKILL.md` (OpenCode, Codex, Gemini CLI, and others).
   If your harness has its own skills directory (for example Claude Code reads
   `~/.claude/skills`), follow your harness's convention and create a relative
   symlink to the canonical copy instead of duplicating files. If you are
   unsure, use `~/.agents/skills/saii` and tell the user where you installed it.
2. **Do not overwrite an existing skill silently.** If
   `<skills-dir>/saii/SKILL.md` already exists, tell the user and ask whether
   to update it before replacing it.
3. **Install from a temporary clone.** Do not clone into a project repository.

   ```sh
   tmp="$(mktemp -d)"
   git clone --depth 1 https://github.com/sagaxp-saii/skills.git "$tmp/skills-repo"
   mkdir -p "$HOME/.agents/skills"
   cp -R "$tmp/skills-repo/skills/saii" "$HOME/.agents/skills/saii"
   rm -rf "$tmp"
   ```

   Adapt the destination to step 1. If `git` is unavailable, fetch the files
   from this repository with your HTTP fetch tool and write
   `skills/saii/SKILL.md` and `skills/saii/references/` under the skills
   directory.
4. **Add the harness link if needed.** If your harness reads another directory
   and you installed to `~/.agents/skills/saii`, create a relative symlink, not
   an absolute one. For example, for Claude Code:

   ```sh
   mkdir -p "$HOME/.claude/skills"
   ln -sr "$HOME/.agents/skills/saii" "$HOME/.claude/skills/saii"
   ```

5. **Verify the install.** Check that `SKILL.md` exists, starts with frontmatter
   containing `name: saii`, and that the `references/` files are present.
6. **Do not handle keys during installation.** Do not create, request, or print
   an SAii MCP key. Keys are created separately by the user in the SAii
   composer and must never appear in a repository, prompt, log, or chat message.
   If the user asks to connect to SAii next, read
   [`skills/saii/references/setup.md`](skills/saii/references/setup.md).
7. **Report what you installed.** Tell the user the installed path, whether you
   created a symlink, and, when available, the repository commit you installed.

## Update and remove

- **Update:** ask your agent to re-run the installation from this repository;
  it must ask before replacing an existing installation.
- **Remove:** ask your agent to remove the installed `saii` skill directory and
  any symlink it created.
- Release notes live in [`CHANGELOG.md`](CHANGELOG.md); tags mark released
  versions.

## License

MIT — see [`LICENSE`](LICENSE).
