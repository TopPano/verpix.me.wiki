##### Table of Contents
* [Git Branching Model](#git-branching-model)
 * [Decentralized but centralized repository](#decentralized-but-centralized-repository)
 * [The main branches](#the-main-branches)
 * [Supporting branches](#supporting-branches)

## Git Branching Model
<img src="https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Git-Branching-Model.png" alt="Image of Git Branching Model" width="70%" height="70%">

### Decentralized but centralized repository
<img src="https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Repository-Model.png" alt="Image of Repository Model" width="60%" height="60%">

Each component of the architecture will have its own project created on GitHub under organization **TopPano**. On the other hand, each project under TopPano organization is the central repository for that component.
 
In the figure above, the **origin** means our central "truth" repository for the project. Each developer pulls and pushes to **origin**. In some cases, for example, a big new feature that requires two or more people to work on, each developer could also pull changes from other peers to form sub teams, before pushing the work in progress to origin prematurely. In the figure above, there are subteams of Alice and Bob, Alice and David, and Clair and David. Technically, form a subteam means nothing more than that Alice has defined a Git remote, named bob, pointing to Bob’s repository, and vice versa.

For each project, we have two types of branches:
* the main branches
* supporting branches

### The main branches

<img src="https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Main-Branches.png" alt="Image of Main Branches" width="40%" height="40%" align="right">

The central repo holds two main branches with an infinite lifetime:
* master
* develop

We consider **origin/master** to be the main branch where the source code of HEAD always reflects a **production-ready state**.

We consider **origin/develop** to be the main branch where the source code of HEAD always reflects a **state with the latest delivered development changes for the next release**. We would also call this the “integration branch”. This is where any automatic nightly builds are built from.

When the source code in the develop branch reaches a stable point and is ready to be released, all of the changes should be merged back into master somehow and then tagged with a release number. How this is done in detail will be discussed further on.

Therefore, each time when changes are merged back into master, this is a new production release by definition. We tend to be very strict at this, so that theoretically, we could use a Git hook script to automatically build and roll-out our software to our production servers everytime there was a commit on master.

### Supporting branches