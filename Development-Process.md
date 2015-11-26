### How to start to work on a project

Each repository under TopPano organization is consider as the central repository, we called it "Truth" repo, of the project. Normally, developer should NOT modify Truth repo directly for management reason. The following are steps for developer to start to work on a project:

1. Fork the project from Truth repo that you want to work on, please **DO NOT** clone the project directly. After forking the project, you will have a copy of the Truth repo under your personal GitHub account.
2. Clone the forked repository to your local workstation.

  ```bash
  $ cd $WORKSPACE
  $ git clone https://github.com/<YOUR_GITHUB_NAME>/<PROJECT_NAME>.git
  ```

3. In your cloned repository, set a remote target to the Truth repo named **upstream**. This remote target is used for synchronizing with Truth repo.

  ```bash
  $ git remote add upstream https://github.com/TopPano/<PROJECT_NAME>.git
  ```

4. Then you are free to make changes to your cloned repository. To contribute to Truth repo, please follow the [Process of Developing a New Feature](#process-of-developing-a-new-feature).

The following figure shows the relationships between Truth repo and repositories you created by fork and clone:

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Git-Repository-Hierarchy.png?token=ADll-Eo6svlf3cDNqzU6eyp1aSi2A81_ks5WYF5jwA%3D%3D" width="60%" height="60%">

### Process of Developing a New Feature

<img src="https://raw.githubusercontent.com/TopPano/toppano.in/master/docs/images/Development-Process.png?token=ADll-NhPXiTJkgmMl10I7Z704jniTHonks5WYGD3wA%3D%3D" alt="Image of Development Process for Feature">