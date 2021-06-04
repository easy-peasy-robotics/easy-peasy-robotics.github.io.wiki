## Create your GitHub account
- If you're not a _GitHubber_ yet, please [**sign up for GitHub**](https://github.com/join) :octocat: (it's free).
  We're going to use [**GitHub**](https://github.com) and [**GitHub Education**](https://education.github.com) during the course for hosting code and material so as collaborating all together ✨  
- Thus, provide a [**complete profile**](https://github.com/settings/profile) :bust_in_silhouette: detailing your:
   - _Name_
   - _Surname_
   - _Email_ (can be kept hidden)
   - _Picture_ (not mandatory, but we appreciate it 😉)
   - _Bio_ (again not mandatory, but appreciated)

⚠️ **Make sure the email you provide is active**: GitHub will send you notifications 🔔.
All this info will help us find you on GitHub even if your _fancy username_ won't give enough hints 😄.

## Join our Course
Once you have a GitHub account, ask us to **join the team** opening a ticket :memo: at our [**Q&A** system](https://github.com/easy-peasy-robotics/easy-peasy-robotics.github.io/issues).

## Prepare your system
Official guidelines for installing the software on different platforms can be browsed on our online [🌐 manual](https://icub-tech-iit.github.io/documentation/sw_installation).

⚠ However, we warmly recommend that you proceed with installing the [**docker image**](#-instructions-to-run-the-docker-container-locally)
we provide for the training (see below).

This is methodologically relevant as we aim to maximize the effectiveness of training hours by focusing on the content
of the course rather than spending time troubleshooting installation snags that may arise along the way.

### 🐳 Instructions to run the Docker container locally
To run the docker container, go through the following steps:
1. Make sure that you have installed [Docker](https://docs.docker.com/get-docker) correctly for your platform.
1. Pull the docker image:
    ```console
    $ docker pull ghcr.io/vvv-school/gitpod:latest
    ```
1. Launch the container:
    ```console
    $ docker run -it -p 6080:6080 --user gitpod --name <container_name> ghcr.io/vvv-school/gitpod:latest
    ```
    where `container_name` is an optional id that the user can specify to ease the later identification of the container.
1. From within the container shell, launch the following scripts:
    ```console
    $ init-icubcontrib-local.sh
    $ start-vnc-session-local.sh
    ```
1. Open up the browser on your host and connect to **`localhost:6080`** to get to the workspace desktop GUI.
    | You should get the outcome below 🎉 |
    | :---: |
    | <img src="https://github.com/easy-peasy-robotics/easy-peasy-robotics.github.io/blob/master/material/misc/docker-desktop-gui.png" width="600" height="-1"> |

#### ⚙ Stop the container
Once done with the container, you can stop it in two different ways:
- Log out from the container shell by pressing **CTRL+D**.
- Stop the container:
   ```console
   $ docker stop <container_name>
   ```

#### ⚙ Restart the container
```console
$ docker start <container_name>
$ docker attach <container_name>
```

#### ⚙ Remove a stopped container
```console
$ docker container rm <container_name>
```

#### ⚙ List containers
```console
$ docker container ls -a
```

#### ⚙ Trim the docker image
To permanently apply to a new image the changes you made to the container, you need to:
1. [Stop the container](#-stop-the-container).
1. Commit the changes to a new image:
    ```console
    $ docker commit <container_name> <image_name>
    ```

#### ⚙ Clean up all resources
```console
$ docker system prune -a
```

### 🔨 Troubleshooting docker
- Stick to standard terminals (opened via `docker attach <container_name>` or via the terminal in VNC) when launching docker commands. We spotted problems when dealing with terminals opened up from within the Docker GUI in Windows.
- If the graphics interface of the container stops somehow working, just start it over by launching again the following command:
    ```console
    $ start-vnc-session.sh
    ```

## ✔ Check your installation
Test whether the following tutorial runs as expected.
1. From the docker desktop GUI, open up a shell.
1. Within the shell terminal, type in the following:
    ```sh
    $ git clone https://github.com/vvv-school/tutorial_cartesian-interface.git
    $ cd tutorial_cartesian-interface/smoke-test
    $ ./test.sh
    ```
    ⚠ Copy-paste does not work from the host to the docker desktop GUI.
    To get around this, simply browse this web page from within the docker desktop straight away: this time, copy-paste will work!

| You should get the outcome below 🎉 |
| :---: |
| ![](https://github.com/vvv-school/tutorial_cartesian-interface/blob/master/assets/output.gif) |

### ☁ Instructions to run the Docker container on the web
You may consider relying on the [Gitpod Cloud IDE](https://gitpod.io) as infrastructure to run the docker image on the cloud:
- Use your GitHub credentials to sign up for Gitpod. You will have [**50 hours/month**](https://www.gitpod.io/pricing) free on public repositories.
- Visit the [Gitpod Integrations](https://gitpod.io/integrations) and make sure that all GitHub options are ticked in.
- Install the [Gitpod browser extension](https://www.gitpod.io/docs/browser-extension/#browser-extension).
- Learn how to deal with our [Gitpod-enabled repositories](https://github.com/robotology/community/discussions/459).
- Browse the hands-on repositories and try out Gitpod.

## Problems?
🤔 Should you experience any problem, don't hesitate to contact us by posting to our 👋 [**Q&A** system](https://github.com/easy-peasy-robotics/easy-peasy-robotics.github.io/issues).

## Gear up
In view of attending the course, there might be still some time you want to exploit to gear up, especially if you feel you can improve your pace by taking some refresher training.

- [Ubuntu: Master the command line](http://ryanstutorials.net/linuxtutorial/commandline.php)
- [CMake](https://cgold.readthedocs.io/en/latest/overview.html)
- [CMake Hello World](https://coderefinery.github.io/cmake/03-hello-world-cmake)
- [C++ Tutorials I](http://www.cplusplus.com/doc/tutorial)
- [C++ Tutorials II](https://www.learn-cpp.org)
- [C++ Building System](https://github.com/green7ea/cpp-compilation)
- [Guidelines to maintain better code](https://bettercodehub.com)
- [Learning Git](http://learngitbranching.js.org)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Interactive Git Cheat Sheet](http://ndpsoftware.com/git-cheatsheet.html)
- [The complete guide to Git](https://git-scm.com/doc)
- [Hello World in GitHub](https://guides.github.com/activities/hello-world)
- [Git and GitHub learning resources](https://help.github.com/articles/git-and-github-learning-resources)
- [GitHub Learning Lab](https://lab.github.com)

#### A.O.B.
- How to trim (survive) [GitHub notifications](https://help.github.com/articles/managing-notifications) 🔔. Disabling them all is not an option 😏. In short, you can subscribe/unsubscribe to conversations in multiple ways, the most relevant being [per **repository**](https://help.github.com/articles/unwatching-repositories) or [per **issue**](https://help.github.com/articles/unsubscribing-from-conversations).
- [![Community](https://img.shields.io/badge/Join-Robotology_Community-blue?style=plastic&logo=github)](https://github.com/robotology/community)