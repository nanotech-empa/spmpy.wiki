# How we develop.

* **Issue first**.
Initiating any modification to the code should typically involve creating an issue.
This encompasses bug reports, inquiries, or requests for additional features.

* **Pull request** (PR) is the response to an issue.
We often make PRs that target the `main` branch.
In the PR description, we write `fixes #NN` where #NN corresponds to the issue ID this PR aims to fix.

* **Pre-commit hooks** are used to improve the quality of the code.
Please apply them before making a PR.
See more in the [corresponding section](#enable-pre-commit-hooks).

* **Test-Driven Development (TDD)**.
We first write a test that defines the desired behaviour of the code and then write code that passes that test.
See more in the [corresponding section](#test-driven-development-tdd).


# Code formatting

The code is automatically formatted using the [pre-commit tool](https://pre-commit.com/).
Some changes are done automatically, some would require manual edits.
Before you open a pull request, please make sure to enable pre-commit in your local copy of the repository

## Enable pre-commit hooks

To enable pre-commit hooks, please do the following steps:
1. Make sure you are in the root folder of the repository.
2. Install ppafm with its development dependencies:
```bash
$ pip install -e .[dev]
````
Note the `-e` option that makes the installation editable: the installed `ppafm` package will read its files from the repository so that if the files are modified, the changes are reflected also in the installed package immediately.

3. Install pre-commit:
```bash
$ pre-commit install
```
Once this is done, any time you run `git commit` - the pre-commit hooks will run automatically, acting on the files with staged changes.

**Pre-commit configuration** can be found in the [`.pre-commint-config.yaml`](https://github.com/nanotech-empa/spmpy/blob/main/.pre-commit-config.yaml) file in the root folder of the repository.

_Not recommended_
If for some reason, you don't want to run pre-commit, you can add the `--no-verify` option: `git commit --no-verify`.
However, we intend to merge PRs that pass the pre-commit checks. This policy will get more strict with time.


# Continuous Integration

The ppafm repository uses a [Continuous Integration](https://en.wikipedia.org/wiki/Continuous_integration) (CI) workflow via [Github Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions).
This means that when certain actions such as pushes and PRs are made, automated workflows are triggered in the Github repository.
These actions are defined in the `.yml` files inside the `.github/workflows` folder at the root of the repository.
You can see the state of the tests for each commit in the commit history, where there is either a green check mark ✅ for success, a red cross ❌ for failure in at least one of the tests, or a yellow circle 🟡 for tests still running.
You can click on the icon to see more details.
You can also see the full history of run actions by clicking on the [Actions](https://github.com/nanotech-empa/spmpy/actions) tab at the top of the page for the repository.
The goal is that all tests are always successful on the `main` branch, but during development on other branches, it is fine if the tests don't always pass.
Just make sure that they pass before merging a PR.