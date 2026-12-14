# To Access CIP-POOL

FAU's "Computer-Investitions-Programm" (CIP) provides over 250 computer workstations, including GPU-equipped systems, for educational and research purposes. Remote access enables students and researchers to use these resources conveniently. Detailed instructions are available in the [official slide](https://www.ai.study.fau.eu/files/2021/10/cip-informatik-en_.pdf).

### Steps to Access the CIP-Pool Remotely

1. **Set Up Your CIP Account**
    - Register with your IDM ID and password at [CIP Account Management](https://account.cip.cs.fau.de/) system.
    - Set a CIP-specific password. You might need to wait couple of hours or 15 minutes for the changes to take effect.
2. **Connect via SSH**
    - For remotely accessing via SSH use the following command: `ssh <idm-id>@<client-id>.cip.cs.fau.de`. When prompted, enter your CIP-Pool password.
    - Replace `<idm-id>` with your FAU IDM ID and `<client-id>` with the desired CIP workstation hostname.
    - Refer to the [CIP Workstations List](https://wwwcip.cs.fau.de/cipPools/roomIndex.en.html) to find available clients, and consult the [services page](https://wwwcip.cs.fau.de/documentation/services.en.html) for additional resources.
3. **Logout**
    - To exit the workstation, simply type: `exit`.

### Remote Development using SSH with Visual Studio Code

1. **Installation**
   - Install an [OpenSSH compatible SSH client](https://code.visualstudio.com/docs/remote/troubleshooting#_installing-a-supported-ssh-client) if one is not already present.
   - Install the [Remote-SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh).
2. **Connect to a remote host**
   - In VS Code, select **Remote-SSH: Connect to Host...** from the Command Palette and use the same `<idm-id>@<client-id>.cip.cs.fau.de`.
   - When it will prompted for password, enter your CIP-Pool password.
   - After a moment, VS Code will connect to the SSH server and set itself up. VS Code will keep you up-to-date using a progress notification and you can see a detailed log in the Remote - SSH output channel.
   - After you are connected, you'll be in an empty window. You can always refer to the Status bar to see which host you are connected to.
   - You can then open any folder or workspace on the remote machine using **File > Open...** or **File > Open Workspace...** just as you would locally!
3. **Directory or files synchronisation**
   - From local to remote host: drag any file or dir to VS Code file explorer, it will automatically add that file or dir into the remote host.
   - From remote host to local: select any file or dir -> right click -> click download.
4. Detailed documentations will be found [here](https://code.visualstudio.com/docs/remote/ssh)!

### Troubleshooting in CIP-Pool

1. **Python/Anaconda Access in CIP-Pool:**
   - If you are not able to load python or anaconda in CIP-Pool that means you didn’t agree to the license of python 3. Please do the following, (i) after connecting to a CIP-Pool workstation remotely via SSH, write the command `module load python` or `module load anaconda` remotely via SSH; (ii) the prompt asking you to agree to the license, after agreeing to the license, you can load python or anaconda on CIP-Pool machines on site.
   - To prevent Conda from activating the base environment by default: `conda config --set auto_activate_base false`
2. **Installing python packages using pip:**
   - Installing packages costs you quota and to install locally, use the `--user` flag, e.g. to install scikit-learn using pip: `pip install --user scikit-learn`
3. **Few useful commands:**
   - To monitor the progress on a NVIDIA GPU: `nvidia-smi`
   - Process viewer and manager: `htop`
   - To check your quota in CIP-Pool: `cip-quota` (allocated space around ~4GB)
   - To browse through your personal files: `ncdu`, then to delete any files click the key 'd', for quitting ncdu window click the key 'q'.
4. **CIP-Pool Temp Dir:**
   - Every student has the option to extend the quota by adding a user-specific folder in the directory **/proj/ciptmp**, around ~16GB.
   - For more informations go to ciptmp dir: `cd /proj/ciptmp` and read the README: `vim README`.
   - To create user specific folder in ciptmp dir: `mkdir /proj/ciptmp/<idm-id>`
   - **Cautions:**
      - When creating a folder, please set and check your directory rights accordingly.
      - To check dir permissions: `ls -la`, example permission, **drwxr-xr-x**, means dir owner has full permissions, while group and others have read and execute permissions.
      - To set read, write and execute settings to owner only use: `chmod 700 <dir-path>`, example permission, **drwx------**.
   - **Tips:** You can create python venv in ciptmp and use accordingly. It might create **.cache**, which you can delete to free-up your space.
