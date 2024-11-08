# 🚥 Code changes

## Open a pull request

Follow the GitHub flow for [collaborating with pull requests].
1. Create a branch
1. Commit changes to it
1. Publish your branch
1. Create a pull request
1. [Respond to feedback] and questions

## Review a pull request

Follow the GitHub flow for [reviewing pull requests].
1. Open the pull request page
1. Inspect the changed files
1. Add feedback or ask questions
1. [Approve the PR] when you're satisfied with the proposed changes

# 🐞 Issues

## Triage new bugs

Filter for new bug reports with the [`inbox` label].

## Fix an issue

Follow the GitHub flow for [using issues].
1. Assign yourself to the issue
1. Create a branch and make code changes
1. Ask questions in the issue as you encounter obstacles
1. Add notes to the issue as you make progress
1. Open a PR with the proposed fixes

# ▶️ Actions

## [Run Tests and Analyzers]

This workflow automatically runs for every pull request creation, pull request update, and pull request merge.
Its purpose is to validate the code's quality by running the tests and analyzers.

Design notes
- As steps execute, they add information to the [job's run summary] by writing to the `$env:$GITHUB_STEP_SUMMARY` variable
  - To safely add emojis to the summary, the steps use the [GitHub emoji aliases], where text like `:ok:` renders to 🆗
- The steps call the tests and analyzers with options so that they write results to JUnit XML formatted files
- When the analyzers find problems, the workflow adds remedy instructions to the run summary
- After the analyzers finish, the workflow generates a report from the JUnit results files using the [test-reporter action]

## [Dependabot Updates]

This workflow automatically runs in two situations:
1. a Python dependency has an update for a security vulnerability
1. the scheduled run executes and queries for new versions

Its purpose is to minimize this project's exposure to vulnerabilities, regularly keep dependencies up to date, and detect new incompatibilities.
When GitHub runs this action, its automated account, dependabot, opens a [new pull request with the upgraded dependency version].

Design notes
- Because this is a `poetry` Python package, we [configure dependabot] to use the `pip` package ecosystem.

[collaborating with pull requests]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests
[Respond to feedback]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request
[reviewing pull requests]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests
[Approve the PR]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews
[`inbox` label]: https://github.com/wireddown/qt-py-s3-daq-app/labels/inbox
[using issues]:https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues

[Run Tests and Analyzers]: https://github.com/wireddown/qt-py-s3-daq-app/actions/workflows/ci.yml
[job's run summary]: https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/workflow-commands-for-github-actions#adding-a-job-summary
[GitHub emoji aliases]: https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md
[test-reporter action]: https://github.com/marketplace/actions/test-reporter

[Dependabot Updates]: https://github.com/wireddown/qt-py-s3-daq-app/actions/workflows/dependabot/dependabot-updates
[new pull request with the upgraded dependency version]: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/about-dependabot-version-updates
[configure dependabot]: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file