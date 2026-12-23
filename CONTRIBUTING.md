# Contributing to incredlabs projects

Thanks for your interest. This guide applies to every public repository in the [incredlabs](https://github.com/incredlabs) organization that does not have its own CONTRIBUTING.md. If a repository has its own, that one takes precedence.

Want your contributions to count for your career? Read [Standing out as a contributor](STANDING-OUT.md).

## Where to start

Labels tell you how ready an issue is for outside help:

| label | meaning |
|---|---|
| `good first issue` | Small and self-contained. A good way to learn a codebase. |
| `help wanted` | The maintainers would welcome a contribution. |
| `documentation` | Docs, examples and write-ups. Often no code needed. |
| `integration` | Connects a project to a tool people already use (LangChain, monitoring). |
| `agent-ready` | The issue names the files involved and has clear "Done when" criteria, so a coding agent (or a person who likes a precise brief) can pick it up. |

Quick links: [good first issues](https://github.com/search?q=org:incredlabs+is:issue+is:open+label:%22good+first+issue%22&type=issues) · [help wanted](https://github.com/search?q=org:incredlabs+is:issue+is:open+label:%22help+wanted%22&type=issues) · [integration issues](https://github.com/search?q=org:incredlabs+is:issue+is:open+label:integration&type=issues). The [org profile](https://github.com/incredlabs) groups them into tracks (Rust, Lua and Python, no code).

We don't use size labels. As a rough guide, a good first issue is a few hours of work, `help wanted` about a day, and anything bigger is worth discussing first.

Some issues are deliberately left without these labels. They usually need a decision from the maintainers or access to release credentials.

Before you start:

1. **Comment on the issue to claim it**, so nobody duplicates the work. If you go quiet for a couple of weeks, someone else may pick it up. Take one issue at a time; once you've had a few merged, move on to `help wanted` work.
2. If the issue is unclear, or you want to take a different approach, ask in the issue first.
3. For larger changes, new features or storage-format changes, open a thread in the **Ideas** category of [Discussions](https://github.com/orgs/incredlabs/discussions) before writing code.

## Make the change

1. Fork the repository and create a branch from `main`, for example `fix/123-short-description`.
2. Read the repository's `AGENTS.md` (or `CLAUDE.md`) if it has one. It lists the build, test, lint and format commands, the project layout, and anything you should not touch.
3. Keep the change focused on one issue. Separate refactors from behaviour changes.
4. Add or update tests for any behaviour change. Changes to on-disk or on-bucket formats need a test that reads data written by the previous version.
5. Run the same checks CI runs before you push. These are in `.github/workflows/`. For most repositories:
   - Rust: `cargo fmt --all -- --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`
   - Python: the repository's lint and format commands (usually `ruff`) and `pytest`
   - Lua: the repository's test runner, as listed in its README

## Open a pull request

- Link the issue in the description (`Fixes #123`).
- Say what you changed, why, and how you tested it.
- Update docs when behaviour changes.
- Small PRs are reviewed faster than large ones.
- Do not edit benchmark figures or performance claims without a reproducible benchmark to back them.

Every pull request gets a review from a maintainer. Contributors are credited in release notes.

### Agent-assisted contributions

Pull requests written with the help of a coding agent are welcome. You are responsible for the change: read it, understand it, run the tests, and be ready to answer review questions about it. Mention in the PR that an agent helped.

## Credit

- Contributors are credited in release notes.
- Once you have a merged contribution, add yourself to **[incredlabs talent](https://github.com/incredlabs/talent)**. Your page links your merged pull requests as proof of work. See [JOINING.md](https://github.com/incredlabs/talent/blob/main/JOINING.md).
- Each project has a contributor team with triage access on public repositories. Invitations are considered once someone has at least four merged pull requests in this organization; they're not automatic.

## Security issues

Do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
