This project's aim was to help me understand the differences and advantages of using `git rebase` or `git merge`.

I invented a fake project, and made commits, merges, and rebases as a simple mock of a potential portion of an actual project's git repo.

This repo is the `rebase` sample.

Please also see the [other repo](https://github.com/boyeatssteak/git-merge-sample-3/) for comparison, and feel free to offer feedback if I've misunderstood or poorly represented something.

NOTES:
 - I tried to follow the [golden rule of rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing#the-golden-rule-of-rebasing)
 - When `merge`ing, I always used the `--no-ff` flag in order to have a more verbose and clear commit history  for comparison's sake.

## Fake Project Steps
Boxes are user commits, circles are nodes where a merge or rebase action happens. Filled circles are required to be merges by the [golden rule](https://www.atlassian.com/git/tutorials/merging-vs-rebasing#the-golden-rule-of-rebasing). Colors indicate branches, black and red being the only branches tracked at origin.
 ![Project Steps](/img/project-steps.jpg)

 ## Comparison of resulting commit histories
 ![Comparing Commit Histories](/img/comparing-commit-histories.jpg)

 ## Links
 Check the commit histories out for yourself:
  - [using rebase](https://github.com/boyeatssteak/git-rebasing-sample-3/commits/master) ([golden rule](https://www.atlassian.com/git/tutorials/merging-vs-rebasing#the-golden-rule-of-rebasing) applied)
  - [using merge](https://github.com/boyeatssteak/git-merge-sample-3/commits/master)