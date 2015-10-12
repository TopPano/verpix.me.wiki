##### Table of Contents
[Git Branching Model](#git-branching-model)

## Git Branching Model
![Image of Git Branching Model](https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Git-Branching-Model.png)

### Decentralized but centralized repository
![Image of Repository Model]
(https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Repository-Model.png)

Each component of the architecture will have its own project created on GitHub under organization **TopPano**. On the other hand, each project under TopPano organization is the central repository for that component.
 
In the figure above, the **origin** means our central "truth" repository for the project. Each developer pulls and pushes to **origin**. In some cases, for example, a big new feature that requires two or more people to work on, each developer could also pull changes from other peers to form sub teams, before pushing the work in progress to origin prematurely. In the figure above, there are subteams of Alice and Bob, Alice and David, and Clair and David. Technically, form a subteam means nothing more than that Alice has defined a Git remote, named bob, pointing to Bob’s repository, and vice versa.

For each project, we have two types of branches:
* the main branches
* the supporting branches

### The main branches

The central repo holds two main branches with an infinite lifetime:
* master
* develop

We consider **origin/master** to be the main branch where the source code of HEAD always reflects a **production-ready state**.

We consider **origin/develop** to be the main branch where the source code of HEAD always reflects a *state with the latest delivered development changes for the next release*. Some would call this the “integration branch”. This is where any automatic nightly builds are built from.



