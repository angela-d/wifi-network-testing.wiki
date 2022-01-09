## Windows Users
Windows users have an [extra step](https://github.com/angela-d/wifi-network-testing/wiki/Windows-Install) required before this app can be used.

## Initial Setup
1. Clone this repo to your hard drive:
    ```bash
    git clone https://github.com/angela-d/wifi-network-testing.git
    ```
2. Navigate to the directory location in your terminal
3. Run `./nettest.sh setup` or `/path/to/nettest.sh setup`, or drag the **nettest.sh** script to your terminal, append *setup* as the first argument and then hit enter
4. After the initial dependency check, you can run without the `setup` argument

That's all there is to it!

## Using It
After initial setup, no additional argument is required.

Run `./nettest.sh` or `/path/to/nettest.sh`, or drag the **nettest.sh** script to your terminal and hit enter

 - See the [customizing wiki](https://github.com/angela-d/wifi-network-testing/wiki/Customizing) for details on how to expand its use or customize features and troubleshooting.

## Post-Setup
For ease of use, consider adding a [symlink](https://github.com/angela-d/wifi-network-testing/blob/master/optional-symlink.md) to your installation.