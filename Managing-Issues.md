This wiki describes how project Juttle deals with triaging incoming issues (bugs, questions, enhancement requests) and the issue lifecycle.

For guidelines on submitting issues, see [CONTRIBUTING.md](https://github.com/juttle/juttle/CONTRIBUTING.md).

[TOC]

## Tracking Issues

We use GitHub issues to track all work for project Juttle. The ones with "idea" label represent future directions of work, the ones with "ehnancement" labels are outstanding feature requests, and the ones with "bug" label are known defects.

Our public [Waffle dashboard](https://waffle.io/juttle/juttle) brings together issues from all Juttle repositories.

The Waffle board also gives an idea of what's being worked on ("In Progress" column), what will be worked on imminently ("Assigned") and soon ("Ready"). The "Backlog" column is not in a perfectly sorted order.

Read more about Waffle and our usage of GitHub labels in [Development Workflow](Development-Workflow.md).

## Bugs

We like to attend to newly filed bugs within a business day or two. When we've looked at the submission, it will acquire a "triaged" label.

Open question: does triage include reproducing the bug?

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

Our public [Waffle dashboard](https://waffle.io/juttle/juttle) gives an idea of where in the queue a given request stands (note that it's not a fully prioritized list).

## Release Notes

We are not yet publishing release notes, please refer to git history to see what got fixed.



