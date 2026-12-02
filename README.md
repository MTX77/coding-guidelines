# Coding Guidelines

An Agent Skill for keeping AI-assisted code changes focused, readable, and easy to verify.

This is my take on the coding guidelines inspired by Andrej Karpathy’s observations about how language models write code. I reworked the guidelines around the mistakes I see in day-to-day development and added rules for working in existing codebases, preserving behavior that callers rely on, and verifying changes through the paths people actually use.

The starting point was [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), originally published by Forrest Chang.

## Engineering Guidelines

The skill focuses on recurring problems I see in AI-assisted development, from assumptions made before the first edit to gaps in verification and code review.

| Recurring issue | Guideline |
| --- | --- |
| Changes based on unverified assumptions | Read the relevant code and its callers before editing. State assumptions that could materially affect the result. |
| Unnecessary abstractions and unrelated edits | Reuse existing code where it fits. Keep the change focused on the request and preserve behavior that existing callers depend on. |
| Gaps in error handling and access control | Validate inputs at trust boundaries and handle relevant failure paths, such as missing or empty values and timeouts. Preserve authentication and per-resource authorization checks where they apply. |
| Verification limited to the edited code | Exercise the normal entry points and relevant edge cases. Run the project’s formatter, linter, and type checks when configured, and report which checks ran. |
| Review findings scattered across multiple outputs | Summarize findings and verification status in a single reply. Create a separate report when requested. |

The full instructions are in [SKILL.md](skills/coding-guidelines/SKILL.md).

## Installation

### With the Skills CLI

With Node.js 22.20 or later, run this from your project root and select your coding agent when prompted.

```sh
npx skills add MTX77/coding-guidelines --skill coding-guidelines
```

To select an agent directly, append `-a codex`, `-a claude-code`, or `-a cursor`. Add `-g` to install the skill for your user account across projects.

### Manual installation

Download the repository and copy the `skills/coding-guidelines` folder into your agent’s skills directory. For Codex, use `.agents/skills/` in your project or `~/.agents/skills/` for all your projects. For Claude Code, use `.claude/skills/` or `~/.claude/skills/`.

Manual installation requires no package manager.

## Usage

Use the skill when implementing a feature, fixing a bug, reviewing a patch, or refactoring existing code. In Codex, invoke it explicitly with `$coding-guidelines`.

## License

This project is released under the [MIT License](https://opensource.org/license/mit).
