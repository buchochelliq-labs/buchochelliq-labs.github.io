# Verlato

**Release notes you can trust, drafted from what your code actually changed.**

Verlato reads the commits between two refs and groups them into changesets the size of a
pull request. It works out what each changeset did, then drafts a changelog entry and
GitHub release notes for you to review and apply.

It is powered by [IntentumDiff](intentumdiff.md), so it reviews every commit structurally.
It knows whether a change is behavioural, additive, a refactoring or move, or formatting
only. It also knows which functions, methods and classes were added, removed, renamed or
re-signatured. For example, a vague `wip` commit that renames a public function gets
flagged as a possible breaking change.

[Read the documentation](https://buchochelliq-labs.github.io/verlato-core/){ .md-button .md-button--primary }
[verlato-core on GitHub](https://github.com/buchochelliq-labs/verlato-core){ .md-button }

```sh
pip install verlato-core    # CPython 3.12+; Linux, macOS, Windows
```

## Where you can use it

- The command line
- The VS Code extension
- Any MCP client, such as Claude Code, Codex or GitHub Copilot

Models are optional and local by default. They see the semantic diff, never your raw
patches, unless you allow it.
