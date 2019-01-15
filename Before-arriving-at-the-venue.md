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
All these info will help us find you on GitHub even if your _fancy username_ won't give enough hints 😄.

## Join our Course
Once you have a GitHub account, ask us to **join the team** opening a ticket :memo: at our [**Q&A** system](https://github.com/easy-peasy-robotics/easy-peasy-robotics.github.io/issues).

Furthermore, make sure that you are also registered on our [**Slack** channel](https://easy-peasy-robotics.slack.com) where we can chat together 🗣

## Prepare your system
Please, **bring your own laptop** 💻 and install the **Virtual Machine** we prepared for the course.

### Download our Virtual Machine
We have made available a **Ubuntu VM** 📀

- Download and install _either one_ of the following two virtualization software:
  - [**VirtualBox**](https://www.virtualbox.org) (free)
  - [**VMWare Player**](http://www.vmware.com/products/player/playerpro-evaluation.html) (available with educational discount)
- Download our **VM** from [**Figshare**](https://figshare.com/s/4a49ce774081aa82bc77).
  - The VM is archived within **multiple ZIP files**. Use your preferred tool to unpack the VM like, e.g., [_7zip_](http://www.7-zip.org/download.html).
- Import the VM with either:
  - **VirtualBox**, during import process:
    - you may be asked to install [_VirtualBox Extension Pack_](https://www.virtualbox.org/wiki/Downloads), it can be installed manually on all OSs or via package manager on Linux OSs;
    - once installed, screen resolution should adjust _automagically_;
  - **VMWare Player**, during import process:
    - you may be asked to _relax_ some constraints on the _OVA/OVF_ format, click **retry**;
    - you may be asked to install _VMWare Tools_, click **yes**;
    - once installed, you may need to adjust the VM screen resolution;
  - [**Parallels on OSX**](https://www.parallels.com/it/products/desktop), if you truly madly and deeply need to use the VM on OSX you will need to do a few things. Currently, conversion directly from _OVA/OVF_ is not supported by Parallels Desktop, one needs then to:
  Download the [**ovftool**](https://code.vmware.com/tool/ovf/4.1.0) from `VMWare` official site and install it on your mac. Once you have it installed, run the following command on the **Terminal**:
    ```
    /Applications/VMware\ OVF\ Tool/ovftool --lax VM_NAME.ova VM_EPR.vmx
    ```
    **NOTE** You need to specify the exact path to `.ova file` instead of `VM_NAME.ova`. The best way is to simply     Drag'n'Drop the _OVA_ file in the Terminal window after --lax (leaving a space between --lax /path). 

    Open **Parallels Desktop** (in the Applications folder) and choose **File** > **Open**.
    Select the `.vmx` file you want to `import`, then click **Open**. 

    **See? easy peasy** 😉 

- Reserve at least **2048 MB** of memory for the VM.
- We also suggest you reserve some Video RAM to smooth out your UX with GUIs. This depends on your system availability, hence there is no recommended size for it.

- VM's **credentials** are:

   | login | password |
   | :---: | :---: |
   | **icub** | **icub** |

- Let's configure [**git**](https://git-scm.com) on your machine. If you have already performed the following steps, you can jump over:
```sh
$ git config --global user.name "firstname lastname"
$ git config --global user.email "valid email"
$ git config --global color.pager true
$ git config --global color.ui auto
$ git config --global push.default upstream
```

### Test your installation
Set your namespace to prevent a clash with other participants when connected to the same network:
```sh
$ yarp namespace /<your-github-username>
```
Launch the yarp name server for the first time
```sh
$ yarpserver --write
```
Open up a new console and run the first check:
```sh
$ yarp check
```
expecting as the final result the string: "***YARP seems okay!***".

Proceed with a more complete demo:
```sh
$ git clone https://github.com/vvv-school/tutorial_cartesian-interface.git
$ cd tutorial_cartesian-interface/smoke-test
$ ./test.sh
```
getting the outcome below :tada:

![animation](https://github.com/vvv-school/tutorial_cartesian-interface/blob/master/misc/output.gif)

:x: If compilation fails, it is likely that the branch `tutorial_cartesian-interface/master` has received commits more recent than the versions of `yarp` and `icub-main` shipped with the VM. To get around this, try to compile one of the available `vvv{yy}` tags instead, in descending order. For example, run `git tag` to query for existing tags and then pick up that corresponding to the latest year:
```sh
$ cd tutorial_cartesian-interface/smoke-test
$ git tag
$ git checkout vvv18
$ ./test.sh
```

## Problems?
🤔 Should you experience any problem, don't hesitate to contact us by posting to our 👋 [**Q&A** system](https://github.com/easy-peasy-robotics/easy-peasy-robotics.github.io/issues) (forum-like service) or through our 🗣 [**Slack** channel](https://easy-peasy-robotics.slack.com) (chat-like service).

## Gear up
In view of attending the course, there might be still some time you want to exploit to gear up, especially if you feel you can improve your pace by taking some refresher training.

- [Ubuntu: Master the command line](http://ryanstutorials.net/linuxtutorial/commandline.php).
- [Tutorial on C++](http://www.cplusplus.com/doc/tutorial).
- [Guidelines to maintain better code](https://bettercodehub.com).
- [Learning Git](http://learngitbranching.js.org).
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf).
- [Interactive Git Cheat Sheet](http://ndpsoftware.com/git-cheatsheet.html).
- [The complete guide to Git](https://git-scm.com/doc).
- [Hello World in GitHub](https://guides.github.com/activities/hello-world).
- [Git and GitHub learning resources](https://help.github.com/articles/git-and-github-learning-resources).
- [GitHub Learning Lab](https://lab.github.com).

#### A.O.B.
- How to trim (survive) [GitHub notifications](https://help.github.com/articles/managing-notifications) 🔔. Disabling them all is not an option 😏. In short, you can subscribe/unsubscribe to conversations in multiple ways, the most relevant being [per **repository**](https://help.github.com/articles/unwatching-repositories) or [per **issue**](https://help.github.com/articles/unsubscribing-from-conversations).
- We have also an active community on [![iCub Research](http://ssl.gstatic.com/images/icons/gplus-32.png)](https://plus.google.com/u/0/communities/116897884020660435466?prsrc=3) you might want to subscribe to 😛.