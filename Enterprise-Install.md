# For use with read-only repos and distribution to end users
If you have no need for this, see the [home install](https://github.com/angela-d/wifi-network-testing/wiki/Home-Install/) wiki.

Before you begin, there's a few things you have to do.

At some point, this process will be simplified.  Third-party use was initially an after-thought.

## Windows Pre-Setup
Your Windows users will need [Git with Git Bash](https://git-scm.com/download/win) already installed - since this application is written in bash/shell, this was the easiest way to make it cross-platform without a complete rewrite. 

Use of the app in Windows utilizes the Bash that's bundled with Git when you install the 3rd-party software option.  Bash is native to Mac & Linux, which forgoes this extra requirement for those operating systems.

  <img src="https://github.com/angela-d/wifi-network-testing/raw/master/img/bashyes.PNG" width="100">

  - During installation setup, be sure to select **Git from the command line and also from 3rd-party software**

## Setup
1. Clone the codebase to a remote repo of your choice
2. Add **read-only** SSH key to the repo.  How exactly it's done depends on where it is; [Bitbucket](https://confluence.atlassian.com/bitbucketserver/ssh-access-keys-for-system-use-776639781.html) or [Github](https://docs.github.com/en/developers/overview/managing-deploy-keys#deploy-keys) are easiest; self-hosted (ssh-only git systems) would be much different.
3. Configure the application to your environment or use-case:
    - Open [installer.sh](https://github.com/angela-d/wifi-network-testing/blob/master/installer.sh) and configure the items at the top of the script, then add your read-only key to the `addkey()` function
4. Modify [config-template.conf](https://github.com/angela-d/wifi-network-testing/blob/master/config-template.conf) with values specific to your environment or use-case.
    - For details on these values, see: [customizing](https://github.com/angela-d/wifi-network-testing/blob/master/CUSTOMIZING.md)
5. Test your setup!  Run `./installer.sh` in your terminal, where the codebase lives.

## Post-Setup
For ease of use, consider adding a [symlink](https://github.com/angela-d/wifi-network-testing/blob/master/optional-symlink.md) to your installation.