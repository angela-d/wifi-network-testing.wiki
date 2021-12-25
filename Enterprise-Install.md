# For use with read-only repos and distribution to end users
If you have no need for this, see the [home install](https://github.com/angela-d/wifi-network-testing/wiki/Home-Install/) wiki.

Before you begin, there's a few things you have to do.

At some point, this process will be simplified.  Third-party use was initially an after-thought.

## Windows Pre-Setup
Using this app on Windows has an [extra requirement](https://github.com/angela-d/wifi-network-testing/wiki/Windows-Install)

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