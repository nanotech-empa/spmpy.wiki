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