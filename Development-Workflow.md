Project maintainers, please follow these guidelines for sanity of work tracking in our [Waffle workflow](Managing-Issues.md#using-waffle). 

You should also abide by the [contributing guidelines](https://github.com/juttle/juttle/blob/master/CONTRIBUTING.md), they target external contributors, but have useful information.

## Working on Issues

As a project maintainer, you will be assigned issues to work on as part of our Waffle-based planning process. You can also self-assign issues by picking up work from "Ready" column, or by reaching into "Backlog".

Pull Requests (PRs) can be opened for existing GitHub issues, or independently. We generally file issues for non-trivial bits of work, while small fixes can start life in a PR without an associated issue.

Be sure to keep enough context in the issue and/or PR so that community can understand why this work is being done.

## Naming Branches

If your PR is for a GitHub issue, include the issue number in your branch name (for example, name your branch "add-flux-capacitor-#88" for GitHub issue #88). When you push code on this branch, the issue will move into "in progress" state automatically (done by our Waffle bot).

If your PR is standalone, not connected to an issue, just give the branch a descriptive name, we prefer hyphenated "what-this-does" branch names.

## PR Keywords

Include one of [GitHub closing keywords](https://help.github.com/articles/closing-issues-via-commit-messages/) in your PR description (for example, "resolves #88"). If you do this, the Waffle dashboard will show this PR as attached to the issue #88, and not standalone. When the PR is merged, the issue will be automatically closed by the Waffle bot.

If you want Waffle to show the PR attached to the issue, but don't want it to close the issue upon merge (because there are multiple PRs for the same issue), use a special Waffle keyword "connects to" in the PR description (for example, "connects to #88"). This only works if the keyword is in PR description, not in the later comments (you can always edit the description).

If you don't use GitHub keywords in your PR to tie it to the GitHub issue, you will need to manually transition the issue by adding label "in progress" and closing it when it's done. That's fine, just more work for you.

## PR Review

Name at least one reviewer on your PR by @mention of their GitHub username. One or more approvals (stated as "+1" or similar on the PR) are needed in order to merge.

If your PR includes changes to documentation, be sure to get those reviewed as well.

## Merging

When your PR has received +1 from a reviewer, and tests pass (as evidenced by a passing Travis badge on the PR), you may merge to master. After merge, the branch should commonly be deleted.

Each merge to master triggers a Travis CI test run. If the Travis build breaks after your merge, you should attend to the problem by fixing whatever broke, or reverting your merge, so master remains green.

