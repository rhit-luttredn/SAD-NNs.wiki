# Setup Remote Development Environment
## Overview
This guide will take you through the steps of setting up your remote development environment on gebru. These steps may also be done on any of the other servers like gauss and will not need to be reproduced between servers.

## Guide
- Before starting, it is recommended that you follow the steps to [setup VSCode remote ssh](https://github.com/rhit-luttredn/SAD-NNs/wiki/Newbie-Guide:-Setup-VSCode-Remote-SSH). This guide assumes you can at least ssh into the server.
1. Start by ssh'ing into the server.
2. Next, we will configure git.
   1. `git config --global user.name <username>`
   2. `git config --global user.email <rose email>`
   4. `ssh-keygen`
      1. User default file to save key
      2. Use an empty password
   5. `cat ~/.ssh/id_rsa.pub`
   6. Copy the full output
   7. In a web browser, open GitHub. In the top right, click your profile picture > Settings > SSH and GPG keys > New SSH Key
   8. Paste the output you had copied from before into the "Key" textbox. In the title enter `gebru` or some other server name.
   9. You should now be able to clone with ssh on the remote server.
3. Set up work directory
   1. `mkdir ~/senior-research`.
      - This will be your primary work directory. The SAD-NNs repo and any external repositories that you are experimenting with will go in here.
   2. `cd ~/senior-research`
   3. Setup python virtual environment for pip
      1. `python3 -m venv .venv`
         - This creates the virtual environment named '.venv'
      2. `ln -s ./.venv/bin/activate`
         - This will create a symbolic link called `activate` making it a little easier to activate the venv.
      3. Use `source activate` to activate the venv. You will see "(.venv)" at the start of your next command line.
         - You must be in the senior-research directory.
      4. Use `deactivate` to deactivate the venv. The "(.venv)" will disappear.
      5. Optionally: Setup venv to be activated from anywhere.
         1. `mkdir ~/bin`
         2. Open `~/.bashrc`. At the very bottom, add `export PATH="$PATH:/home/<username>/bin"`. Save and exit.
         3. `source ~/.bashrc`
         4. `ln -s ~/senior-research/.venv/bin/activate ~/bin/sr-activate`
         5. `chmod +x ~/bin/sr-activate`
         6. Now from anywhere, you should be able to use `source sr-activate` to activate the venv.
4. Clone this repository.
   1. `cd ~/senior-research`
   2. `git clone git@github.com:rhit-luttredn/SAD-NNs.git --recurse-submodules`
5. Install Poetry and the dependencies (make sure your environment is activated).
   1. `pip3 install poetry`
   2. `poetry install`