# Setup Remote SSH
## Overview
This wiki details how to setup VSCode to remote SSH into Rose-Hulman's gebru server. Additional steps to setup the other servers like gauss will be noted along the way.

## Guide
1. Start by opening VSCode, and adding the "Remote - SSH" extension.
2. Next, add the server you wish to connect to as an ssh host
   1. Click the blue button in the bottom left corner
   2. Select "Connect to Host..." > "+ Add New SSH Host..."
   3. Enter `ssh <username>@gebru.csse.rose-hulman.edu -X -Y`
      - A couple of our scripts require X11 forwarding which allows ssh to send GUI stuff. If you want to get that working, check out the "Setup X Server" section towards the bottom of this page.
   4. It will prompt you to choose a configuration file. Select `C:\Users\<username>\.ssh\config`
   5. Optionally: To add the other servers, repeat these steps, but swap out gebru with the name of the server you wish to use.
3. Ensure you have done step 2 correctly by ssh'ing into gebru.
   1. Click the blue button in the bottom left corner.
   2. Select "Connect to Host..." > "gebru.csse.rose-hulman.edu"
      - For other servers, swap out gebru.
   3. It may prompt you for a platform. Choose "Linux".
   4. It may prompt you about a fingerprint, select "Continue"
   5. Once prompted for a password, enter your Rose-Hulman password.
4. Optionally, you may setup password-less ssh.
   1. On your Windows computer, ensure that you already have an ssh key.
      1. Open an Powershell or Git Bash terminal and navigate to `C:\Users\<username>\.ssh`
      2. Type `dir` on Powershell, or `ls` on Git Bash
      3. Make sure you have a file named `id_rsa.pub` or a similarly named file. If so, move on to 4ii.
      4. If you do not have such a file, generate it with `ssh-keygen`.
      5. Press enter to save the key to the default file.
      6. When asked for a password, press enter for no password.
   2. Add the key to the server.
      - Note: These steps will not need to be reproduced for the other servers.
      1. Open a Git Bash terminal, or if you don't have Git Bash, a Powershell terminal.
      2. If in Git Bash, enter `ssh-copy-id <username>@gebru.csse-rose-hulman.edu`. If in Powershell, enter `C:\Users\<username>\.ssh\id_rsa.pub | ssh <username>@gebru.csse.rose-hulman.edu "cat >> .ssh/authorized_keys"`
      3. If prompted about a fingerprint, enter `yes`
      4. Enter your Rose-Hulman password.
      5. Test the key has been added by reproducing the steps in (3). It should NOT prompt you for a password.
5. Congrats! Your VSCode should now be setup for Remote SSH. To connect, repeat the steps in (3). Start editing files with `code <file>`

## Additional Notes
- Make sure you have VSCode's Python extension downloaded if you do not have it already!
- When developing, I recommend opening the home directory in VSCode, that way you can see all your files.
- Once you have set up your remote development environment, ensure VSCode uses the correct Python interpreter.
  1. In VSCode, while ssh'ed, press `Ctrl+Shift+P`. 
  2. Search for "Python: Select Interpreter" and select that option.
  3. Select "+ Enter interpreter path..." > "Find..."
  4. Enter `/home/<username>/senior-research/.venv/bin/python3`

### Setup X Server
In order for the GUI scripts we have to work, you will need to install a Windows X Server application. (Don't worry it's dummy easy)
1. If you didn't follow this guide to setup your ssh, then you probably don't have X11 forwarding enabled. Make sure that's setup:
   1. On your local machine, go to `C:\User\<user>\.ssh\config`
   2. For each server host, add two lines: `ForwardX11 yes` and `ForwardX11Trusted yes`
   3. UNTESTED: Now Remote SSH should connect with X11 forwarding enabled.
      - If this happens to not be the case, you should remove the hosts from your ssh config, and just readd them as described in step 2 of the Guide above.
2. Download and install [Xming](https://sourceforge.net/projects/xming/)
3. Run XLaunch and use all the default settings.
   - If you want to stop it, you can see it in your system tray
4. **REMEMBER:** XLaunch will stop if you shutdown or restart your computer. You will have to remember to start this application again.
5. **ALSO REMEMBER:** You can not run any of these GUI scripts on gebru (and probably hinton). You must run them on gauss (or noether).
   - I'm guessing this is because gebru doesn't have even an integrated graphics card or something.