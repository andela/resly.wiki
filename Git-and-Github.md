## Git Workflow
Here is a summary of our Git Workflow, which is a slight modification of [the workflow described here](http://nvie.com/posts/a-successful-git-branching-model/)

You create a feature branch:
```
$ git checkout -b feature/myfeature develop
```

Push the feature branch to remote once completed, and the branch will be created on the remote (origin) i.e. our Github repo.
```
$ git push origin feature/myfeature
```

Go to Github and send a pull request  (against the `develop` branch) describing the changes you've been (summary of all the commits).

Once the changes have been made, you can now delete the feature branch:
(a) On Remote:
```
$ git push origin --delete feature/myfeature
```
(b) And, on Local:
```
git branch --delete feature/myfeature
```

## Naming of the Branches
We will mainly have the following branches:

- `master` branch
- `develop` branch
- _Feature branches_, which will adopt the naming convention `feature/<feature-name>`
- _Hot Fix branches_, which will adopt the naming convention `hotfix-<issue-number>`

## Commit Messages
- Most, if not all commit messages should have a subject and a body - see [these 5 tips of a good commit message](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message).
- Make reference to the _Github issue number_ and _Pivotal Tracker Story ID_ in the body of the commit message.

here is an example:

```
add README.md

[Finishes #123456]

this will allow people to know what our page is about
```
OR, if the story is not complete, but you want to refer to the `story ID`:

```
add README.md

Refers to [#123456]

this will allow people to know what our page is about
```