A branching strategy, therefore, is the strategy that software development teams adopt when writing, merging and deploying code when using a version control system.
It is essentially a set of rules that developers can follow to stipulate how they interact with a shared codebase.
There is no such thing as the perfect strategy. The strategy you choose will depend on your team and the nature and complexity of your project and so this should be evaluated on a case-by-case basis.

A branching strategy aims to:
* Enhance productivity by ensuring proper coordination among developers
* Enable parallel development
* Help organize a series of planned, structured releases
* Map a clear path when making changes to software through to production
* Maintain a bug-free code where developers can quickly fix issues and get these changes back to production without disrupting the development workflow

A good branching strategy should have the following characteristics:
* Provides a clear path for the development process from initial changes to production
* Allows users to create workflows that lead to structured releases
* Enables parallel development
* Optimizes developer workflow without adding any overhead.
* Enables faster release cycles
* Efficiently integrates with all DevOps practices and tools such as different version control systems
* Offers the ability to enable GitOps (if you require it)

## What are Branches in Git
In Git, a branch is essentially a reference or a pointer to the latest commit in a given context; it’s not a container for commits! As you create new commits in the new branch, Git creates new pointers to track the changes. Git branches, then, can be seen as a pointer to a snapshot of your changes.

`-> meaning that branches after merging back to upstream master are "gone", only commits persist`

## Strategies

### Task Branching
At Atlassian, we focus on a branch-per-task workflow. Every organization has a natural way to break down work in individual tasks inside of an issue tracker, like Jira Software. Issues then becomes the team's central point of contact for that piece of work. Task branching, also known as issue branching, directly connects those issues with the source code. Each issue is implemented on its own branch with the issue key included in the branch name. It’s easy to see which code implements which issue: just look for the issue key in the branch name. With that level of transparency, it's easier to apply specific changes to main or any longer running legacy release branch.

`-> this is cool if we use JIRA, but I won't issues will be embedded (I hope) in the PRs and stay in the logs that way. Also branches "disappear" after merging, making us loose context this way?!`

### GitHub Flow
As the name suggests, this strategy was introduced by GitHub, aiming to provide a simple and lightweight approach to manage the development. It adheres to the following guidelines when managing the source control with a single primary branch.
master. The primary branch where code is branched off from and merged to. Anything in the master branch is deployable.
* Any change (feature/bug) is made in a new branch derived from the master with a descriptive branch name describing the development.
* Commit to the development branch locally and regularly push to the branch.
* Create a pull request once the development is done so that the code can be reviewed.
* Once the code is reviewed and approved, it must be tested in the branch before merging to the master branch.
* From this point, users can immediately deploy the master branch with the new changes.

Advantages of GitHub Flow
* Relatively simpler approach with a simple workflow
* Clean and easily readable Git history
* Ability to easily integrate into CI/CD pipelines
* Ideal when you need to maintain a single production version

Disadvantages of GitHub Flow
* An oversimplified approach that is not suitable when dealing with release-based developments
* Not suitable when maintaining multiple versions of the code
* Can lead to unstable production code if branches are not properly tested before merging with the master


### Scaled Trunk Based Development

Smaller teams can commit directly to the shared trunk after build and functionality tests. However, for larger teams, development can be broken down into feature/bug-fix branches. Then, developers will push code to specific branches continuously, and this code can be verified via pull requests and tested before finally merging into the shared trunk. This approach enables development teams to both:
* Scale seamlessly without overburdening the shared trunk
* Maintain all the changes in a more organized and manageable manner

When it comes to deployment, TBD uses feature flags to manage the developments in the shared trunk. Using these feature flags, teams can toggle portions of code on or off for the build process and deploy only the necessary code in production environments.
Advantages of Trunk Based Development


Disadvantages of Trunk Based Development
* Non-experienced developers might find this approach daunting as they are directly interacting with the shared trunk (master)
* Improperly managed feature flags can lead to issues
* Shifting from more traditional methods such as Git Flow can be difficult


# research outcomes

* -> GitFlow is what most RD project utilise, however for a single-dev project this is really overkill.
* -> GitLab Flow is interesting, but it's aimed for many environment setups, not something I'm looking for.
* -> Trunk-based development sounds appealing, as it's really straight-forward and CI/CD friendly, however I still want to have PRs in the repo for CI test runs and for issue tracking, etc. It also promote feature-flagging, which I'm not interested in in this project.
* -> GitHub Flow is what I have in mind, certainly before this research.
https://docs.github.com/en/get-started/using-github/github-flow

## decision

I'll run the project with a GitHub/Trunk-based hybrid, where every session (month) will have it's temporary branch, which when done, gets merged into `master`.
Master will have branch-protection on, and will auto-merge once the CI checks pass on the PR.

# references / resources:
* https://launchdarkly.com/blog/git-branching-strategies-vs-trunk-based-development/
* https://www.jetbrains.com/teamcity/ci-cd-guide/concepts/branching-strategy/
* https://www.engati.com/blog/git-branching-strategies
* https://medium.com/@selvamraju007/git-branching-strategies-a6eafe4541ae
* https://learn.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance?view=azure-devops
* https://blog.mergify.com/the-best-git-branching-strategies/
* https://medium.com/@anshita.bhasin/different-branching-strategies-a4988b24b9b5
* https://www.perforce.com/blog/vcs/best-branching-strategies-high-velocity-development
* https://medium.com/@sreekanth.thummala/choosing-the-right-git-branching-strategy-a-comparative-analysis-f5e635443423
* https://www.abtasty.com/blog/git-branching-strategies/
* https://www.atlassian.com/agile/software-development/branching
* https://www.bmc.com/blogs/devops-branching-strategies/
* https://www.abtasty.com/blog/git-branching-strategies/