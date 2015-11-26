##### Table of Contents
* [An overview of Git branching model](#an-overview-of-git-branching-model)
* [Decentralized but centralized repository](#decentralized-but-centralized-repository)
* [The main branches](#the-main-branches)
* [Supporting branches](#supporting-branches)
  * [Feature branches](#feature-branches)
    * [Creating a feature branch](#creating-a-feature-branch)
    * [Incorporating a finished feature on develop](#incorporating-a-finished-feature-on-develop)
  * [Release branches](#release-branches)
    * [Creating a release branch](#creating-a-release-branch)
    * [Finishing a release branch](#finishing-a-release-branch)
  * [Hotfix branches](#hotfix-branches)
    * [Creating a hotfix branch](#creating-a-hotfix-branch)
    * [Finishing a hotfix branch](#finishing-a-hotfix-branch)
* [Reference](#reference)

### An overview of Git branching model

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Git-Branching-Model.png?token=ADll-OFacDbRuXt6qNH4xr71JGdbtSjLks5WYGOewA%3D%3D" alt="Image of Git Branching Model" width="70%" height="70%" align="middle">

### Decentralized but centralized repository
<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Repository-Model.png?token=ADll-FO7BEZucBngHRiFqRbiHgnhU7bmks5WYGS_wA%3D%3D" alt="Image of Repository Model" width="60%" height="60%" align="middle">

Each component of the architecture will have its own project created on GitHub under organization **TopPano**. On the other hand, each project under TopPano organization is the central repository for that component.
 
In the figure above, the **origin** means our central "truth" repository for the project. Each developer pulls and pushes to **origin**. In some cases, for example, a big new feature that requires two or more people to work on, each developer could also pull changes from other peers to form sub teams, before pushing the work in progress to origin prematurely. In the figure above, there are subteams of Alice and Bob, Alice and David, and Clair and David. Technically, form a subteam means nothing more than that Alice has defined a Git remote, named bob, pointing to Bob’s repository, and vice versa.

For each project, we have two types of branches:
* the main branches
* supporting branches

### The main branches

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Main-Branches.png?token=ADll-DpysTZvKKy7KDfG7lFy1OHTFZmtks5WYGT4wA%3D%3D" alt="Image of Main Branches" width="40%" height="40%" align="right">

The central repo holds two main branches with an infinite lifetime:
* master
* develop

We consider **origin/master** to be the main branch where the source code of HEAD always reflects a **production-ready state**.

We consider **origin/develop** to be the main branch where the source code of HEAD always reflects a **state with the latest delivered development changes for the next release**. We would also call this the “integration branch”. This is where any automatic nightly builds are built from.

When the source code in the develop branch reaches a stable point and is ready to be released, all of the changes should be merged back into master somehow and then tagged with a release number. How this is done in detail will be discussed further on.

Therefore, each time when changes are merged back into master, this is a new production release by definition. We tend to be very strict at this, so that theoretically, we could use a Git hook script to automatically build and roll-out our software to our production servers everytime there was a commit on master.

### Supporting branches

Supporting branches are used for aiding, for examples, parallel development between team members, ease tracking features, prepare for production releases and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we will use:
* Feature branches
* Release branches
* Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. We will walk through them in a minute.

By no means are these branches “special” from a technical perspective. The branch types are categorized by how we use them. They are of course plain old Git branches.

#### Feature branches

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Feature-Branches.png?token=ADll-JWbouEFLs_BkFZko9gwQ8VBeC3Oks5WYGU5wA%3D%3D" alt="Image of Feature Branches" width="25%" height="25%" align="right">

May branch off from:

&nbsp;&nbsp;&nbsp;&nbsp;develop

Must merge back into:

&nbsp;&nbsp;&nbsp;&nbsp;develop

Branch naming convention:

&nbsp;&nbsp;&nbsp;&nbsp;anything except master, develop, release-\*, or hotfix-\*

Feature branches are used to develop new features for the upcoming or a distant future release. When starting development of a feature, the target release in which this feature will be incorporated may well be unknown at that point. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

Feature branches typically exist in developer repos only, not in **origin**.

##### *Creating a feature branch*

When starting work on a new feature, branch off from the **develop** branch.

```bash
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

or if you were using git-flow:

```bash
$ git flow feature start myfeature
```

This creates a new branch: *feature/myfeature*. Commits are then made to this branch as normal.

##### *Incorporating a finished feature on develop*

Finished features may be merged into the **develop** branch definitely add them to the upcoming release:

```bash
$ git checkout develop
Switched to branch "develop"
$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).
$ git push origin develop
```

The **--no-ff** flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature. Compare:

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/--no-ff.png?token=ADll-IRGde7paeYhLxdr3Y-jMU3zvoVwks5WYGVzwA%3D%3D" alt="Image of Merging with flag --no-ff" width="70%" height="70%"  align="middle">

In the latter case, it is impossible to see from the Git history which of the commit objects together have implemented a feature—you would have to manually read all the log messages. Reverting a whole feature (i.e. a group of commits), is a true headache in the latter situation, whereas it is easily done if the --no-ff flag was used.

If you were using git-flow:

```bash
$ git flow feature finish myfeature
```

This merges code into **develop** and deletes the *feature/myfeature* branch.

#### Release branches

May branch off from:

&nbsp;&nbsp;&nbsp;&nbsp;develop

Must merge back into:

&nbsp;&nbsp;&nbsp;&nbsp;develop AND master

Branch naming convention:

&nbsp;&nbsp;&nbsp;&nbsp;release-\*

Release branches support preparation of a new production release. They allow for last-minute dotting of i’s and crossing t’s. Furthermore, they will use for minor bug fixes and preparing meta-data for a release (version number, build dates, etc.). By doing all of this work on a release branch, the **develop** branch is cleared to receive features for the next big release.

The key moment to branch off a new release branch from develop is when develop (almost) reflects the desired state of the new release. At least all features that are targeted for the release-to-be-built must be merged in to develop at this point in time. All features targeted at future releases may not—they must wait until after the release branch is branched off.

It is exactly at the start of a release branch that the upcoming release gets assigned a version number—not any earlier. Up until that moment, the develop branch reflected changes for the “next release”, but it is unclear whether that “next release” will eventually become 0.3 or 1.0, until the release branch is started. That decision is made on the start of the release branch and is carried out by the project’s rules on version number bumping.

##### *Creating a release branch*

Release branches are created from the develop branch. For example, say version 1.1.5 is the current production release and we have a big release coming up. The state of develop is ready for the “next release” and we have decided that this will become version 1.2 (rather than 1.1.6 or 2.0). So we branch off and give the release branch a name reflecting the new version number:

```bash
$ git checkout -b release-1.2 develop
Switched to a new branch "release-1.2"
$ ./bump-version.sh 1.2
Files modified successfully, version bumped to 1.2.
$ git commit -a -m "Bumped version number to 1.2"
[release-1.2 74d9424] Bumped version number to 1.2
1 files changed, 1 insertions(+), 1 deletions(-)
```

After creating a new branch and switching to it, we bump the version number. Here, bump-version.sh is a fictional shell script that changes some files in the working copy to reflect the new version. (This can of course be a manual change—the point being that some files change.) Then, the bumped version number is committed.

This new branch may exist there for a while, until the release may be rolled out definitely. During that time, bug fixes may be applied in this branch (rather than on the develop branch). Adding large new features here is strictly PROHIBITED. They must be merged into develop, and therefore, wait for the next big release.

If you were using git-flow:

```bash
$ git flow release start 1.2
```

This will create a *release/1.2* branch from **develop**.

##### *Finishing a release branch*

When the state of the release branch is ready to become a real release, some actions need to be carried out. First, the release branch is merged into master (since every commit on master is a NEW RELEASE *by definition*, remember). Next, that commit on master must be tagged for easy future reference to this historical version. Finally, the changes made on the release branch need to be merged back into develop, so that future releases also contain these bug fixes.

The first two steps in Git:

```bash
$ git checkout master
Switched to branch "master"
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2
```

The release is now done, and tagged for future reference.

To keep the changes made in the release branch, we need to merge those back into **develop**, though. In Git:

```bash
$ git checkout develop
Switched to branch "develop"
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)
```

This step may well lead to a merge conflict (probably even, since we have changed the version number). If so, fix it and commit.

Now we are really done and the release branch may be removed, since we don't need it anymore:

```bash
$ git branch -d release-1.2
Deleted branch release-1.2 (was ff452fe).
```

If you were using git-flow:

```bash
$ git flow release finish 1.2
```

This merges your *release/1.2* changes back into both **master** and **develop**.

#### Hotfix branches

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Hotfix-Branches.png?token=ADll-PXFX4Bdl_HbddsHxoAniMRq-Y1jks5WYGbjwA%3D%3D" alt="Image of Hotfix Branches" width="40%" height="40%" align="right">

May branch off from:

&nbsp;&nbsp;&nbsp;&nbsp;master

Must merge back into:

&nbsp;&nbsp;&nbsp;&nbsp;develop AND master

Branch naming convention:

&nbsp;&nbsp;&nbsp;&nbsp;hotfix-\*

Hotfix branches are very much like release branches in that they are also meant to prepare for a new production release, albeit unplanned. They arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a hotfix branch may be branched off from the corresponding tag on the master branch that marks the production version.

The essence is that work of team members (on the develop branch) can continue, while another person is preparing a quick production fix.

##### *Creating a hotfix branch*

Hotfix branches are created from the master branch. For example, say version 1.2 is the current production release running live and causing troubles due to a severe bug. But changes on develop are yet unstable. We may then branch off a hotfix branch and start fixing the problem:

```bash
$ git checkout -b hotfix-1.2.1 master
Switched to a new branch "hotfix-1.2.1"
$ ./bump-version.sh 1.2.1
Files modified successfully, version bumped to 1.2.1.
$ git commit -a -m "Bumped version number to 1.2.1"
[hotfix-1.2.1 41e61bb] Bumped version number to 1.2.1
1 files changed, 1 insertions(+), 1 deletions(-)
```

**DON'T FORGET** to bump the version number after branching off!

Then, fix the bug and commit the fix in one or more separate commits.

```bash
$ git commit -m "Fixed severe production problem"
[hotfix-1.2.1 abbe5d6] Fixed severe production problem
5 files changed, 32 insertions(+), 17 deletions(-)
```

If you were using git-flow:

```bash
$ git flow hotfix start 1.2.1
```

##### *Finishing a hotfix branch*

When finished, the bugfix needs to be merged back into **master**, but also needs to be merged back into **develop**, in order to safeguard that the bugfix is included in the next release as well. This is completely similar to how release branches are finished.

First, update **master** and tag the release:

```bash
$ git checkout master
Switched to branch "master"
$ git merge --no-ff hotfix-1.2.1
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2.1
```

Next, include the bugfix in develop, too:

```bash
$ git checkout develop
Switched to branch "develop"
$ git merge --no-ff hotfix-1.2.1
Merge made by recursive.
(Summary of changes)
```

**NOTE: when a release branch currently exists, the hotfix changes need to be merged into that release branch, instead of develop**. 

Back-merging the bugfix into the release branch will eventually result in the bugfix being merged into develop too, when the release branch is finished. (If work in develop immediately requires this bugfix and cannot wait for the release branch to be finished, you may safely merge the bugfix into develop now already as well.)

Finally, remove the temporary branch:

```bash
$ git branch -d hotfix-1.2.1
Deleted branch hotfix-1.2.1 (was abbe5d6).
```

If you were using git-flow:

```bash
$ git flow hotfix finish 1.2.1
```

This, like a release branch (since it essentially is a type of release branch), commits the changes to both **master** and **develop**.

### Reference
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* [Open sourcing a Python project the right way](https://www.jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/)