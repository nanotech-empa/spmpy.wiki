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

# Git cheat sheet

## The basics

Probably the most often used git command is to check the status of the repository:

```bash
git status
```
It shows the current branch name, updated files, staged files, and files that Git does not track.

To pull changes from the remote repository type:

```bash
git pull
```

To push changes to the remote repository type:
```bash
git push
```

## File tracking

A new file put in the Git repository is not tracked by Git.
You can check it by placing a new file in your repository and running:

```bash
git status
```

The first thing one needs to do is to _stage_ the file by running:
```bash
git add file
```

Once this is done, Git recognises the file as "new".
The file is now considered "staged".
The staged file(s) can further be committed to the git history by running:

```bash
git commit -m "The commit message."
```

After a file has been committed, Git starts tracking it.
Any changes done to the file will be recognized and reported when calling `git status`.


## Branches

The `main` branch is the branch that usually contains the most recent changes and should (almost) never be modified directly.
That means you should avoid doing `git push` from the local `main` branch.

To introduce a new change one should ideally create a new branch and do the modifications there:

```bash
git checkout -b new-branch
```

Usually, one does a few commits to the `new-branch` and then pushes the branch to GitHub:

```bash
git push # will fail but will give you the right command, insert it below:
<copy the command from git output>
```

Once the branch is pushed to GitHub, one can go ahead and make a pull request (PR).
Till the PR is open, the new commits pushed to the `new-branch` will be listed in the PR.

Once the PR is approved, one can go ahead and _merge_ it to the `main` branch.
We recommend using "Squash and merge" for that.
"Squash and merge" means all the commit from the current branch will be squashed into one and put on top of `main`.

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

# Tests

The goal of the automated tests is to ensure that the code behaves in consistent ways, ideally according to the documentation.
This does not mean that we cannot ever change the behaviour of the code, but rather if we do, the tests help to make sure that it is intentional rather than by accident.
Good tests are usually black-box tests that only test behaviour without caring about the implementation details so that we can refactor the code internally without having to rewrite the tests.

During the CI workflow, [`pytest`](https://docs.pytest.org/en/7.4.x/) automatically executes all functions starting with `test_` inside all .py files starting with `test_` inside the `tests` folder.
The code coverage for the current tests is not very good, so if you are ever modifying some part of the code that is not yet tested, consider writing a test for it.
You can look at any of the existing files in the current `tests` folder for examples of how to write the tests.
Make sure the function name starts with `test_` and includes at least one `assert` statement that should fail if the code is not working correctly.
The tests themselves are not tested, but during the writing of the tests, it is often good to do a sanity check by intentionally breaking the code and seeing that the test fails.

# Test-Driven Development (TDD)

TDD typically involves the following steps:

1. Write a test that fails since the code is not written yet.
2. Write a minimal code that makes the test succeed.
3. Improve the quality of the code with better design and maintainability.

# Make a new release

To create a new release, clone the repository, install development dependencies with `pip install -e '.[dev]'`, and then execute `bumpver update [--major|--minor|--patch] [--tag-num --tag [alpha|beta|rc]]`.
This will:

  1. Create a tagged release with a bumped version and push it to the repository.
  2. Trigger a GitHub actions workflow that creates a GitHub release and publishes it on PyPI. The new release should appear on the [Releases](https://github.com/Probe-Particle/ppafm/releases) page within a few minutes.

Additional notes:

  - Use the `--dry` option to preview the release change.
  - The release tag (e.g. a/b/rc) is determined from the last release.
    Use the `--tag` option to switch the release tag.
  - To update the tag number, use the `--tag-num` option.
  - This package follows [semantic versioning](https://semver.org/).


Examples:

```bash
bumpver update --minor  # To update minor version, e.g. 1.0.0 -> 1.1.0 or 1.0.0b0 -> 1.1.0b0
```

```bash
bumpver update --patch  # To update patch version, e.g. 1.0.0 -> 1.0.1 or 1.0.0b0 -> 1.0.1b0
```

```bash
bumpver update --tag-num  # To update tag number, e.g. 1.0.0b0 -> 1.0.0b1
```

```bash
bumpver update --patch --tag alpha  # To make an alpha release with the next patch number, e.g. 1.0.0 -> 1.0.1a0
```

```bash
bumpver update --tag final  # To make a final release (no tag), e.g. 1.0.0b0 -> 1.0.0
```
