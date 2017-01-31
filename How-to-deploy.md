## Requirements:
git<br />
java<br />
python version 3 or later, with pip<br />
curl

## Install PyGithub module for python
Open admin command prompt<br />
Run the command **pip install PyGithub**

## Set up your E:\ and Y:\ drives
Many paths are hard-coded to use the<br />
- E drive for storing temporary files<br />
- Y drive for \\egnytemtl\elc
If you don't have this configuration or can't change your drive letter, let me know so we can fix this.

## Get Sikuli-Bot source code on the deployment machine
git clone + checkout

## Personal access token for PyGithub
Create a personal access token in the github account used by the bot.<br />
https://help.github.com/articles/creating-an-access-token-for-command-line-use/<br /><br />
Copy the token in a text file "token.txt" and put it in the Sikuli-Bot folder.

## SSH key for cloning Analyst sources
Create a new SSH key without passphrase. I repeat: NO PASSPHRASE.<br />
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/<br /><br />
Add the public key to the github account used by Sikuli-Bot.<br />
https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/<br /><br />
Save the **id_rsa** and **id_rsa.pub** files in the folder **E:\application\github\\.ssh**

## Dev resources
Copy **Y:\shared\dev\resources\Sikuli** folder to **E:\dev\resources\Sikuli**<br />
Create an environment variable **DEVRESOURCES** and give it the value **E:\dev\resources**<br />

## Test files location
Create an environment variable **INSIGHT_TEST_LOCATION** and give it the value **Y:\Shared\dev\Builds\Analyst\TestFiles**

## Enable access to Y: to admin console
Open regedit<br />
If not present create the DWORD value **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\EnableLinkedConnections**<br />
Set the value to **1**<br />
reboot your machine

## Install software required for testing Geoscience Analyst
### ioGAS
Y:\Shared\Installers, Egnyte & VOIP How To Docs\_Installers\ioGas\6.0\ 64 bits installer<br />
License server host: **sbs2011** port: **31415**

### Geoscience Analyst
A recent development build. FULL INSTALLER.<br />
Y:\Shared\Scratch\_Autobuild\Insight<br />
The Sikuli-Bot only test the patch installers to save time. Which is why you have to install the full installer once.

## Create a task to run the Sikuli Bot script
Open Windows "Task Scheduler"<br />
Create a task that runs the sikulibot.py script every 10 minutes<br />
![](https://github.com/lotfimira/Sikuli-Bot/blob/master/doc/sikuli_bot_1.png)
![](https://github.com/lotfimira/Sikuli-Bot/blob/master/doc/sikuli_bot_2.png)
![](https://github.com/lotfimira/Sikuli-Bot/blob/master/doc/sikuli_bot_3.png)
![](https://github.com/lotfimira/Sikuli-Bot/blob/master/doc/sikuli_bot_4.png)

Launch the task<br />

## Prevent the computer from going into sleep mode after delay of inactivity

## DONE!