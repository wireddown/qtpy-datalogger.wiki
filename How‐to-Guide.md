# 🧪 Add a test

# 🐞 Debug code

In VS Code, [debug settings] are configured in `.vscode/launch.json`, and the project has one defined already that launches the `qtpy_datalogger` program.
Modify or add new configurations to suit the debugging situation.

1. To start debugging the **code**
   - [set a breakpoint] where you want the debugger to pause the program
   - then press `F5` to launch the debugger
1. To start debugging a **test**
   - switch to [the Test Explorer view]
   - set a breakpoint in the test code
   - click the Debug button.
1. Once the debugger reaches the breakpoint
   - [use the debug actions] to execute the code line-by-line
   - use the Debug and Run view to [inspect variables]
1. To experiment with live data while the program is paused
   - [use the debug console] to create new variables and evaluate expressions

# 🔦 Search code history

In VS Code, use these commands to trace file and line history.
Open the command input with `Ctrl + Shift + P`.
- **Git: View History** -- show every commit for the entire repository
- **Git: View File History** -- show the commits that changed the selected file
- **Git: View Line History** -- show the commits that changed the selected line
- **GitLens: Show Commit Graph** -- show an illustration of the branches and their history

On the command line, [use `git log`] to search and show history.

```pwsh
# Show the most recent 5 commit messages
git log --oneline --max-count 5

# Search the commit messages for a string
git log --grep "search string"

# Show the line changes for the most recent commit
git log --patch --max-count 1

# Search the line changes for a string
git log -G "search string"
```

# 📦 Update dependencies

This project uses the [dependabot action] to regularly update dependencies on a schedule.

To update dependencies on-demand, [use `poetry update`].

```pwsh
# Update all dependencies
poetry update

# Update dependencies by name
poetry update ruff
```

# ✨ Update version

This project uses [Semantic versioning], with three version fields: `Major.Minor.Patch`.
- We increment the `Patch` number for **bug fixes**.
- We increment the `Minor` number for **new features**.
- We increment the `Major` number for **API changes**.

To update the version of the project, [use `poetry version`].

```pwsh
# Show the current version
poetry version

# Increment the version's patch number: 4.1.1 becomes 4.1.2
poetry version patch

# Increment the version's minor number: 4.1.1 becomes 4.2.0
poetry version minor

# Increment the version's major number: 4.1.1 becomes 5.0.0
poetry version major
```

# 🚀 Release

# ▶️ Manage GitHub Actions

## Creating a new workflow

1. Create a branch
1. Create a new yml file in the `.github\workflows` folder
1. Define the workflow in the yml file
1. Publish your branch
1. Perform an action that triggers the workflow
   - For example, if the workflow uses `on: pull_reqeust`, then create a pull request to cause GitHub to run the workflow

## Resources

- [Events that trigger workflows]: configure your workflows to run when specific activity on GitHub happens
- [Evaluate expressions in workflows and actions]: use variables and functions to make decisions in a workflow
- [Workflow contexts]: use runtime information from the workflow's jobs, steps, and environments
- [Workflow syntax for GitHub Actions]: keywords and values that can be used to define your workflow
- [Use cases and examples]: read explanations of common workflows tasks and features
- [awesome-actions]: a curated list of awesome actions to use on GitHub
- [Troubleshooting]: tools and logging options you can use to identify problems

## Practical exercises

- [Hello GitHub Actions]: Learn how to create workflow files, trigger workflows, and find workflow logs
- [Test with Actions]: Learn how to create a workflow that runs tests and produces test reports


[debug settings]: https://code.visualstudio.com/docs/python/debugging#_set-configuration-options
[set a breakpoint]: https://code.visualstudio.com/docs/editor/debugging#_breakpoints
[the Test Explorer view]: https://code.visualstudio.com/docs/editor/testing#_automatic-test-discovery-in-test-explorer
[use the debug actions]: https://code.visualstudio.com/docs/editor/debugging#_debug-actions
[inspect variables]: https://code.visualstudio.com/docs/editor/debugging#_data-inspection
[use the debug console]: https://code.visualstudio.com/docs/editor/debugging#_debug-console-repl

[use `git log`]: https://git-scm.com/docs/git-log

[dependabot action]: ../Project-Workflows#dependabot-updates
[use `poetry update`]: https://python-poetry.org/docs/cli/#update
[use `poetry version`]: https://python-poetry.org/docs/cli/#version
[Semantic versioning]: https://semver.org/

[Events that trigger workflows]: https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows
[Evaluate expressions in workflows and actions]: https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/evaluate-expressions-in-workflows-and-actions
[Workflow contexts]: https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/accessing-contextual-information-about-workflow-runs
[Workflow syntax for GitHub Actions]: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
[Use cases and examples]: https://docs.github.com/en/actions/use-cases-and-examples
[awesome-actions]: https://github.com/sdras/awesome-actions/blob/main/README.md
[Troubleshooting]: https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/troubleshooting-workflows

[Hello GitHub Actions]: https://github.com/skills/hello-github-actions
[Test with Actions]: https://github.com/skills/test-with-actions
