If while following the steps above you run into either the `CREATE DATABASE shuttle_tracker;` command hanging or `tar -xvzf [swift-archive]` returning error messages then you may need to update WSL to version 2. Note, this solution only works for windows users.

1. Upgrade from WSL 1 to WSL 2.
    1. Download and install the WSL kernel update, https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi.
    2. Open the Windows Command Prompt as administrator.
    3. Run `wsl -l -v`, this will show you a list of installed linux distributions.
    4. Run `wsl --set-version [distribution] 2`, where [distribution] is the distribution listed in step 2 that you want to update.
    5. Run `wsl -l -v` again to verify the wsl version has been updated.
2. Enable Windows Features.
    1. Open "Turn windows features on or off" by searching it in windows.
    2. Enable the following features,
        - Virtual Machine Platform
        - Windows Hypervisor Platform/Hyper V
        - Windows Subsystem for Linux
    4. Hit ok and restart your computer to finish enabling.