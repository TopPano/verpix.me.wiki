##### Table of Contents
[Git Branching Model](#git-branching-model)

## Git Branching Model
![Image of Git Branching Model](https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Git-Branching-Model.png)

### Decentralized but centralized repository
![Image of Repository Model]
(https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Repository-Model.png)

The **origin** means our central "truth" repository. Each developer pulls and pushes to **origin**. But besides the centralized push-pull relationships, each developer may also pull changes from other peers to form sub teams. For example, this might be useful to work together with two or more developers on a big new feature, before pushing the work in progress to origin prematurely. In the figure above, there are subteams of Alice and Bob, Alice and David, and Clair and David.

Technically, this means nothing more than that Alice has defined a Git remote, named bob, pointing to Bob’s repository, and vice versa.