# Standing out as an incredlabs contributor

A merged pull request is good. One that people can find, that you can explain in an interview, and that leads to your next piece of work is better. None of this is required; it's what tends to help if you want your open-source work to count.

## 1. Make your work easy to find

- **Star the projects you use or work on.** Starred repos show on your profile and help other people find the project.
- **Work from a fork.** Your fork shows on your profile, and it's the normal way to open a pull request.
- **Follow [incredlabs](https://github.com/incredlabs)** to see new projects and issues in your feed.
- **Follow the people you've worked with**: whoever reviewed your code, or whose code you reviewed.

Do these because they're true. Star what you'd recommend and follow people you've actually worked with; mass-starring and follow-for-follow get noticed for the wrong reasons.

## 2. Be visible in the conversation

- **Reply on issues.** Reproduce a bug, confirm a fix works, or point to the line of code that answers a question.
- **Review other people's pull requests.** You don't need to be a maintainer. A careful review that catches one real problem helps more than a quick approval.
- **Answer questions** in [Q&A discussions](https://github.com/orgs/incredlabs/discussions/categories/q-a). If you solved something last week, someone is stuck on it this week.

Keep comments specific. "I'd like to work on this" plus a two-line plan gets you assigned; "+1" doesn't help anyone.

## 3. Contributor teams

Each project has a contributor team with triage access on public repositories: members can label, assign and close issues, and are asked to review pull requests in their area. Invitations are considered once someone has at least four merged pull requests in this organization and has helped others (reviews, answers, triage). It's a judgement, not an automatic step.

## 4. Put it on your CV

- **Link the merged pull requests**, not just the repository.
- **Say what the project is and what changed**, in one line. For example:
  - *Added a LangChain store adapter to Liath, an open-source embedded memory engine for AI agents queried with Lua (link to PR).*
  - *Added a Prometheus metrics endpoint to ORMDB, an open-source Rust database that fetches whole object graphs in one round-trip (link to PR).*
- **Count reviews too.** "Reviewed 5 pull requests on an embedded Rust database" is a real line.
- Once you have a merged pull request, add yourself to **[incredlabs talent](https://github.com/incredlabs/talent)**.

## 5. Write about what you built

One short post about a real problem you solved is worth more than a long list of PRs: the bug you found and how you proved the fix, a benchmark you ran, or what you learned on your first contribution. Post it wherever you write, then share the link in [Show and tell](https://github.com/orgs/incredlabs/discussions/categories/show-and-tell). Link the PR, and don't present experimental features as production systems.

## 6. Let a coding agent update your profile README

A coding agent such as Claude Code, Codex, Cursor or Copilot can update your `<username>/<username>` profile README. Try something like:

> Look at my merged pull requests and reviews in the incredlabs organization with the `gh` CLI, then add an "Open source" section to the README in my `<username>/<username>` repo: each project with a one-line description and links to my merged PRs, in plain language. Keep my existing content, don't invent anything, and show me the diff before committing.

Check the result before you push. You're responsible for what it claims.

## Where to start

- [Contributing guide](CONTRIBUTING.md)
- [Good first issues](https://github.com/search?q=org%3Aincredlabs+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues)
- [Discussions](https://github.com/orgs/incredlabs/discussions)
