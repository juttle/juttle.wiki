This wiki describes how project Juttle deals with triaging incoming issues (bugs, questions, enhancement requests) and the issue lifecycle. Our tools are GitHub Issues and [Waffle](https://waffle.io/juttle/juttle).

For guidelines on submitting issues, see [CONTRIBUTING.md](https://github.com/juttle/juttle/CONTRIBUTING.md).

Topics:
- [Using Waffle](#using-waffle)
- [GitHub Labels](#github-labels)
- [Tracking Issues](#tracking-issues)
- [Bugs](#bugs)
- [Questions](#questions)
- [Enhancement Requests](#enhancement-requests)
- [Release Notes](#release-notes)

## Using Waffle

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

## Tracking Issues

We use GitHub issues to track all work for project Juttle. The ones with "idea" label represent future directions of work, the ones with "ehnancement" labels are outstanding feature requests, and the ones with "bug" label are known defects.

Our public [Waffle dashboard](https://waffle.io/juttle/juttle) brings together issues from all Juttle repositories.

The Waffle board also gives an idea of what's being worked on ("In Progress" column), what will be worked on imminently ("Assigned") and soon ("Ready"). The "Backlog" column is not in a perfectly sorted order.

New issues land in the "Incoming" Waffle column and await triage by one of the project maintainers. Triage results in placing the issue into "Backlog" so it can be scheduled for work, or in closing the issue if it's a duplicate, invalid, or otherwise not suitable to be worked on. 

## Bugs

We like to attend to newly filed bugs within a business day or two. When we've looked at the submission, it will acquire a "triaged" label.

:question: Open question: does triage include reproducing the bug?

If we have further questions, we will ask them on the GitHub issue, and the submitter will get an email notification. 

If it's clearly a bug that should be fixed, we will get it assigned for work, and PR will be attached to the issue when work is underway. When the PR merges, the bug will be considered fixed, and the GitHub issue will be automatically closed. At that point, the master branch will have the bugfix; publishing the new release to npm will happen a bit later.

## Questions

We aim to answer newly filed questions (ie, GitHub issues with label "question") within a business day or two. When we have answered the question satisfactorily, we will close the issue. We do not currently have an FAQ but the search across closed GitHub issues with label "question" can be helpful to users. We may eventually move answers to an FAQ.

If the answer is "you ran into a bug", we remove label "question" and add label "bug" to the issue. 

If the answer leads us to consider a new enhancement, a new GitHub issue with label "enhancement" should be filed, and the question should get answered with something like "This is not yet supported, see issue X. Meanwhile, you can do things Y and Z as workarounds". (If the question is a 1:1 mapping with the enhancement, we may replace labels on that issue.)

## Enhancement Requests

We like to respond to enhancement requests within a week. We will comment on the issue and mark it with "triaged" label once we understand how to handle the request. We may need to ask the submitter additional questions first, before we are able to triage it. 

If we are unable to honor the request, we will close the issue with an explanation. 

The "triaged" requests enter our backlog and eventually get scheduled for work. 

Our Waffle dashboard gives an idea of where in the queue a given request stands (note that it's not a fully prioritized list).

## Release Notes

We are not yet publishing release notes, please refer to git history to see what got fixed when.



