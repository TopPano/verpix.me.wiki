### How to start to work on a project

Each repository under TopPano organization is consider as the central repository, we called it "Truth" repo, of the project for all the developers. Normally, we won't modify Truth repo directly. For developer to start working on a project, please follow the steps listed below:

1. Fork the project you want to work on, please **DO NOT** clone the project directly. After forking the project, you will have a copy of the Truth repo under your personal GitHub account.
2. Clone the forked repository under your personal GitHub account to your local workstation.
3. In your cloned repository, set a remote target to the Truth repo named **upstream**.

```bash
$ git remote add upstream https://github.com/ezsystems/ezpublish.git
```

<img src="https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Git-Repository-Hierarchy.png" alt="Image of Git Repository Hierarchy" width="60%" height="60%">

### Process of Developing a New Feature

<img src="https://raw.githubusercontent.com/weitingchou/toppano.com/master/docs/images/Development-Process.png" alt="Image of Development Process for Feature">