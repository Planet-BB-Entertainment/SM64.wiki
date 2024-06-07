# How to install
## Setup Environment
### Windows
1. turn on virtualization in your bios
2. run `wsl --install`
3. an Ubuntu terminal will pop up, follow the instructions
4. Close the terminal once done and open the command prompt
5. check the drop down menu in the tabs and press Ubuntu ![Screenshot (7)](https://github.com/Planet-BB-Entertainment/SM64/assets/96386154/aaf500fe-0763-49e5-86c6-56f5c578dc98)
6. enter commands `sudo apt update` and `sudo apt upgrade`
7. enter the command `cd ~ && explorer.exe .`
8. do what is in this screenshot ![womp womp, your computer cant display the image](https://user-images.githubusercontent.com/79979276/162232620-72229f2f-3351-45af-9ee4-a3496c55589f.png)
9. right click the Ubuntu folder and select Map network drive.
10. a window will appear, it is recommended to select U:
11. press finish and now you will be able to access your Linux environment from the explorer.
12. run the command `sudo apt install -y binutils-mips-linux-gnu build-essential git libcapstone-dev pkgconf python3 gcc-mips-linux-gnu`
13. enter command `sudo apt install git`
14. install GitHub for desktop from [here](https://desktop.github.com/)
15. install vscode from [here](https://code.visualstudio.com/docs/?dv=win64user)
16. install the WSL [extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) extension for VScode
17. install the C/
### Chromebook
1. go to settings
2. go to About ChromeOS
3. go to Linux development enviroment
4. enable it (recommended to have 10 gb for linux)
5. enter commands `sudo apt update` and `sudo apt upgrade`
6. enter command `sudo apt install -y binutils-mips-linux-gnu build-essential git libcapstone-dev pkgconf python3 gcc-mips-linux-gnu`
7. enter command `sudo apt install git`
8. enter command `wget -qO - https://apt.packages.shiftkey.dev/gpg.key | gpg --dearmor | sudo tee /usr/share/keyrings/shiftkey-packages.gpg > /dev/null`
9. enter command `sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/shiftkey-packages.gpg] https://apt.packages.shiftkey.dev/ubuntu/ any main" > /etc/apt/sources.list.d/shiftkey-packages.list'`
10. enter command `sudo apt update`
11. enter command `sudo apt install github-desktop`
12. once installation is finished, enter command `github desktop`
## setting up the repository
1. once setupped, press file and clone repository
2. set path to `U:\home\<username>`, obviously replacing `<username>` with your Ubuntu username
3. press URL ![Screenshot 2024-06-03 173454](https://github.com/Planet-BB-Entertainment/SM64/assets/96386154/a2969e51-a852-4879-8ad1-4ff35f908a11)
4. enter the URL `Planet-BB-Entertainment/SM64`
5. a popup might show asking what are you going to do with the project, press for my own projects
6. 