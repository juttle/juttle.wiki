Project maintainers, please follow these guidelines for sanity of work tracking in [Waffle](https://waffle.io/juttle/juttle).

[TOC]

## What is Waffle

We have a public [Waffle dashboard](https://waffle.io/juttle/juttle) which is a handy UI to view and manage GitHub issues and PRs. Our Waffle board combines issues and PRs from [all Juttle repositories](Project-Organization.md) in a single place. Waffle UI is an easy way for us to plan/manage work, while keeping all information entirely in GitHub, and publicly viewable.

The Waffle board has several columns that group issues/PRs to show the workflow:

Incoming -> Backlog -> Ready -> Assigned -> In Progress -> Done

Waffle has no storage backend, it always reads live issue information from GitHub, and all integration is based on labels. The [FAQ](https://github.com/waffleio/waffle.io/wiki/FAQs) explains how it all works. Inside Waffle, you can see how it's configured by looking at Settings/Columns.

Issues can be moved from one column to another, at which point Waffle automatically changes their labels in GitHub (for us those changes are made by `jut-test` user). 
Issues can be updated, assigned, commented on from the Waffle UI.

It's also easy to file new issues from Waffle, you get to pick which repository to file them against.

Waffle is handy for searching open issues across repositories. You can set the filter (in upper right corner) to "Issues Only" so PRs won't be displayed; it also supports search on issue titles by entering search terms in the filter box. Note that closed issues are only displayed for 7 days, those are best searched in GitHub UI for individual repo (for example [open issues in juttle repo](https://github.com/juttle/juttle/issues)).

In order to keep Waffle operating properly, and also to make sense of issue types and states when viewing them in the GitHub UI, we rely on GitHub labels.

## GitHub Labels

We use these GitHub labels for issue types:

Label       | Meaning
----------- | --------
bug         | Code doesn't work as intended
enhancement | Request to support a new feature or behavior
question    | How do I do thing X in Juttle? Why doesn't thing Y work?
idea        | Future work direction, bigger and fuzzier than "enhancement"
test        | Testing task (add tests, fix tests)
docs        | Documentation issue (add docs, fix docs)
task        | Internal task (code cleanup, refactoring) with no user facing impact
performance | Performance issue

We use these GitHub labels for issue transitions (used by Waffle):

Label       | Waffle Column | Meaning
----------- | ------------- | --------
(no label)  | Incoming      | Newly filed issues, or new PRs by contributors, for triage
triaged     | Backlog       | Reviewed by project maintainers and added to backlog
ready       | Ready         | Short-listed to be worked on soon (next sprint)
assigned    | Assigned      | Assigned to a person to be worked on now (current sprint)
in progress | In Progress   | Actively being worked on (has a branch, has open PR)
(no label)  | Done          | Closed issues, aged out of Waffle after 7 days

There is no label for "done" issues, they get closed when done. There is no state transition label on brand new issues either, we only ask for issue type label (bug, question etc.) to be set, to help with triaging.

The labels "triaged", "ready" and "assigned" are commonly set automatically when people move issues from one Waffle column to another.

## Working on Issues

As a project maintainer, you will be assigned issues to work on as part of our Waffle-based planning process. You can also self-assign issues by picking up work from "Ready" column, or by reaching into "Backlog".

Pull Requests (PRs) can be opened for existing GitHub issues, or independently. We generally file issues for non-trivial bits of work, while small fixes can start life in a PR without an associated issue.

Be sure to keep enough context in the issue and/or PR so that community can understand why this work is being done.

The issue lifecycle is discussed on [Managing Issues wiki](Managing-Issues.md)

## Naming Branches

If your PR is for a GitHub issue, include the issue number in your branch name (for example, name your branch "add-flux-capacitor-#88" for GitHub issue #88). When you push code on this branch, the issue will move into "in progress" state automatically (done by our Waffle bot).

If your PR is standalone, not connected to an issue, just give the branch a descriptive name, we prefer hyphenated "what-this-does" branch names.

## PR Keywords

Include one of [GitHub closing keywords](https://help.github.com/articles/closing-issues-via-commit-messages/) in your PR description (for example, "resolves #88"). If you do this, the Waffle dashboard will show this PR as attached to the issue #88, and not standalone. When the PR is merged, the issue will be automatically closed by the Waffle bot.

If you want Waffle to show the PR attached to the issue, but don't want it to close the issue upon merge (because there are multiple PRs for the same issue), use a special Waffle keyword "connects to" in the PR description (for example, "connects to #88"). This only works if the keyword is in PR description, not in the later comments (you can always edit the description).

If you don't use GitHub keywords in your PR to tie it to the GitHub issue, you will need to manually transition the issue by adding label "in progress" and closing it when it's done. That's fine, just more work for you.

