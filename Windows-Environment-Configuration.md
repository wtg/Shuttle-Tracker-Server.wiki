1. Install Ubuntu in the Windows Subsystem for Linux (WSL).
    1. Install Ubuntu from the Microsoft Store.
        - The latest version of the “main” Ubuntu store listing should be 22.04. If it isn’t, then use the dedicated 22.04 LTS store listing.
    3. Open the newly installed Ubuntu app.
    4. Complete the guided Ubuntu set-up process.
2. Download and unpack Swift.
    1. Go to the [Swift download page](https://www.swift.org/download/).
    2. Copy the download link for Swift 5.7 for Ubuntu 22.04 on your processor architecture (either `x86_64` or `aarch64`).
    3. Open an Ubuntu terminal as `root`.
    4. Run `apt-get install binutils gh git gnupg2 libc6-dev libcurl4 libedit2 libgcc-9-dev libpython2.7 libsqlite3-dev libsqlite3-0 libstdc++-9-dev libxml2 libz3-dev pkg-config postgresql tzdata uuid-dev wget zlib1g-dev`
    5. Run `cd ~/`.
    6. Run `wget [swift-link]`, where `[swift-link]` is the link that you copied in step 2.ii.
    7. Run `tar -xvzf [swift-archive]`, where `[swift-archive]` is the path to the archive file that you dowloaded in step 8.
    8. Run `rm [swift-archive]` to remove the downloaded archive file.
    9. Run `mv [swift-directory] swift`, where `[swift-directory]` is the Swift directory that was created in step 5.
        - `[swift-directory]` should be the same as `[swift-archive]`, minus the `.tar.gz` suffix.
    10. Run `echo 'export PATH="$PATH":/root/swift/usr/bin' >> ~/.bashrc`.
    11. Close the Ubuntu terminal.
3. Set up PostgreSQL.
    1. Open an Ubuntu terminal as `root`.
    2. Run `service postgresql start`.
    3. Run `su postgres`.
    4. Run `psql`.
    5. Run `CREATE DATABASE shuttle_tracker;`.
        - Make sure to include the semicolon!
    6. Run `ALTER USER postgres PASSWORD '[sql-password]';`, where `[sql-password]` is a new password of your choice.
        - Make sure to include the semicolon!
        - `[sql-password]` doesn’t have to be secure because your local PostgreSQL server won’t be accessible over the Internet. However, the password _will_ be stored in plain text, so don’t reuse a different password that does need to remain secure.
    7. Type `\q` and hit the Return key.
    8. Close the Untuntu terminal.
4. Install and configure Visual Studio Code.
    1. Install Visual Studio Code from the Microsoft Store.
    2. Open Visual Studio Code.
    3. Select the “Extensions” sidebar.
        - The sidebar picker should be on the left side of the window.
    4. Search for “Swift”.
    5. Install the extension in the search results that’s named “Swift” and that’s published by “Swift Server Work Group”.
        - Make sure to install the right extension; other extensions might not offer the features that you’ll need to work on Shuttle Tracker Server.
    6. Search for “Remote - WSL”.
    7. Install the extension in the search results that’s named “Remote - WSL” and that’s published by “Microsoft”.
    8. Close Visual Studio Code.
5. Clone the Shuttle Tracker Server repository.
    1. Open an Ubuntu terminal as `root`.
    2. Run `cd /mnt/c/Users/[win-username]/Documents/`, where `[win-username]` is your Windows username.
        - You can use a different path if you prefer to keep your local Shuttle Tracker working copy elsewhere, but make sure that it’s still within `/mnt/c/` so that your Windows environment can easily see it.
    3. Run `gh auth login` and follow the prompts to sign in to your GitHub account.
        - It’s recommended that you select the HTTPS protocol because some tools don’t work well with Git authentication over SSH.
        - Make sure to respond with `Y` to the prompt that asks if you want to authenticate Git with your GitHub credentials.
        - You’ll probably find it easiest to authenticate with a Web browser instead of a token when you’re prompted to choose between those two options.
    4. Run `gh repo clone wtg/Shuttle-Tracker-Server`.
    5. Close the Ubuntu terminal.
6. Build and run the server.
    1. Open Visual Studio Code.
    2. In the bottom-left corner of the window, click the green button with two opposing arrowheads.
    3. Select “Open Folder in WSL…”.
    4. Navigate to and select your local Shuttle Tracker Server folder.
    5. If prompted, select “Yes, I trust the authors”.
    6. Select the “Extensions” sidebar.
        - The sidebar picker should be on the left side of the window.
    7. Click “Install in WSL: Ubuntu” for “Swift”.
        - This should automatically install both “Swift” _and_ “CodeLLDB” in WSL.
    8. If prompted, select “Global”.
    9. In the “Run” menu, select “Open Configurations”.
    10. In the `launch.json` file that’s opened, add the following JSON snippet to both existing configurations.
        ```json
        "env": {
            "POSTGRES_HOSTNAME": "localhost",
            "POSTGRES_USERNAME": "postgres",
            "POSTGRES_PASSWORD": "[sql-password]"
        }
        ```
    11. In the “Run” menu, select “Start Debugging”.
        - The first build might take a while. Future builds should be much faster.
        - If the first build fails, then try again. Sometimes, the build system unexpectedly exits too early.
        - If a connection failure is reported in the console, then open a new Ubuntu terminal as `root` and run `service postgresql start`.

Currently, the server is configured to use the default PostgreSQL database, not the `shuttle_tracker` database that you created while following the above instructions. This could cause issues in the future if we change the database schema, so you might want to edit `configure.swift` to refer to the custom database. Don’t commit the change, though.

Visual Studio Code might complain that your local Shuttle Tracker Server folder is in the Windows filesystem instead of the Ubuntu filesystem, which can cause performance issues. You can relocate the folder to the Ubuntu filesystem if you want to try to improve performance, but then other Windows tools, such as Git GUIs, might not be able to see it.

## Common Errors

If while following the steps above you run into either the `CREATE DATABASE shuttle_tracker;` command hanging or `tar -xvzf [swift-archive]` returning error messages then you may need to update WSL to version 2. Note, this solution only works for windows users.

1. Enable Windows Features.
    1. Open "Turn windows features on or off" by searching it in windows.
    2. Enable the following features,
        - Virtual Machine Platform
        - Windows Hypervisor Platform/Hyper V
        - Windows Subsystem for Linux
    3. Hit ok and restart your computer to finish enabling.
2. Upgrade from WSL 1 to WSL 2.
    1. Download and install the WSL kernel update, https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi.
    2. Open the Windows Command Prompt as administrator.
    3. Run `wsl -l -v`, this will show you a list of installed linux distributions.
    4. Run `wsl --set-version [distribution] 2`, where [distribution] is the distribution listed in step 2 that you want to update.
    5. Run `wsl -l -v` again to verify the wsl version has been updated.

## Setting up postgresql gui (pgadmin)

This step is optional and up to the users preference. It will install pgadmin, a gui tool for managing postgresql servers. You will still need to use linux to open the local postgresql server.

1. Download pgadmin.
    1. Go to the [Pgadmin download page](https://www.pgadmin.org/download/).
    2. Select the corresponding distribution, Windows, MacOs, etc.
    3. Select the newest version to download it, if it takes you to another page select pgadmin4-....exe to download.
    4. Run the installation exe and follow the directions, select default options if you are unsure.
2. Setup pgadmin.
    1. Open ubuntu and run service postgresql start as root.
    2. Open pgadmin, if it's you're first time it will give the option of a master password to protect your server passwords.
    3. Click create new server and give it an appropriate name.
    4. Go to the connection tab and put "localhost" as the hostname/address, make sure postgres is the username and set password to the password you chose when first setting up environment [sql-password], you can now save the server.
    5. If you haven't already created the database earlier using "CREATE DATABASE shuttle_tracker" you can do the same here by right clicking databases under your server and pressing Create->Database..., name it shuttle_tracker and hit save.
