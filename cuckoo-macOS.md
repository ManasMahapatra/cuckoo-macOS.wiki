# Setting up Cuckoo for macOS analysis
## Host Machine : Linux
### Installing macOS as Guest over Linux host
Installing macOS over Linux is not that mainstream because of hardware and driver compatibility issues. First clear up your terminal and update your repositories, ```sudo apt-get update && apt-get upgrade```. Once system is up to date, install the following dependencies:
1)  VirtualBox ≥ 5.2 with Extension Pack (```sudo apt-get install virtualbox-6.0```)
2)  Coreutils, Unzip and wGet (```sudo apt-get install coreutils wget unzip -y```)
3)  dmg2img (```sudo apt-get install dmg2img -y```)

Once the aforementioned dependencies are cleared, download the ```setup_guest.sh``` script in this repository.
```wget https://raw.githubusercontent.com/ManasMahapatra/cuckoo-macOS/master/setup_guest.sh```. 

Give the script executable permission, ```chmod +x setup_guest.sh``` and then execute it.

The script will take care of downloading the latest macOS Mojave version and install it over your VirtualBox instance. However make sure to have a fast enough internet speed as the process including several large files, both from the guest and the host machine. Once the script runs the installer over the vbox instance, it will start asking to press enter when the terminal prompt or language or utility window is ready. 

**Please be patient while pressing to continue. Only continue when the terminal is ready with the prompt. As the script types command into the VM with _vboxmanage controlvm_, it won't execute properly if it is allowed to enter command before terminal prompts.** Once the installer completes it's process, it would take up-to 15-30 minutes to complete installation depending upon your system resources.

After this you will have fresh installation of macOS over your VBox instance, and the script will guide you through some of the steps before it can continue setting up the environment for cuckoo. If you want to proceed manually _**(recommended as of now [testing purposes])**_, terminate the script and follow along the following instructions.

### Setting up the Guest Environment for Cuckoo manually
**Enable Auto-Login and Disable authentication prompt for _SUDO_**

As you have must have provided a username and a password while setting up macOS, it's time to enable auto login, so that cuckoo can fire up the machine hassle free.
1) Open "System Preferences" and navigate to "Users and Groups". Click on the lock icon on bottom and enter the password you have set when prompted. Click on the "Login Options" on the bottom of left panel.
2) Under Automatic Login Dropdown, select your username. Close System Preferences and fire up a terminal.
3) Enter ```sudo visudo``` and change the line FROM ```$ %admin ALL=(ALL) ALL``` TO ```%admin ALL=(ALL) NOPASSWD: ALL```, save and exit.(Make sure you properly insert, save and quit in the vim editor ;)
4) Restart the VM and make sure it logins automatically, and sudo doesn't prompt authentication. If it doesn't work, please repeat the above steps properly.

**Installing necessary dependencies and Cuckoo agent**

Make sure you have internet connection over your guest machine and then follow the instructions.
1) Install latest Homebrew:
```ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```
2) Install Python:
```HOMEBREW_NO_AUTO_UPDATE=1 brew install python```
3) Install Pip: 
```sudo easy_install pip && pip install --upgrade pip```
4) Install Pillow (Python Library):
```sudo pip install Pillow```
5) Install wget: 
```HOMEBREW_NO_AUTO_UPDATE=1 brew install wget``` 

As disabling csrutils will require us to go into recovery mode and we need to have proper mac hardware to go into that, we can not disable csrutils over Guest machine resulting which we can not write to certain paths manually. Hence for most manual scripts we will house it over /Users/Shared.
1) Install Cuckoo agent:
```cd /Users/Shared/ && wget https://raw.githubusercontent.com/cuckoosandbox/cuckoo/master/cuckoo/data/agent/agent.py```.
2) *_Optional_ Set up a cronjob to keep the agent running:
```sudo crontab -e``` and enter ```* * * * * python /Users/Shared/agent.py```, save and quit.

**Setting up the Network**

By default the machine will be loaded with the NAT configuration. Shut down the machine (if active), open your VirtualBox console, go over network settings and select "Host Only" or "Bridged" mode.

Once that's done, select a static IP for your Linux machine. Fire up your mac VM ```vboxmanage startvm "macOS Mojave"```, and configure a static IP for your Guest machine as well.

**Setting up Xnumon**

For monitoring background activities during the sample execution we are using xnumon ([Github](https://github.com/droe/xnumon)). Follow the instructions to set up xnumon in the guest OS:

1) Download Xnumon:
```wget https://mirror.roe.ch/rel/xnumon/xnumon-0.1.7.2.pkg```
2) Install xnumon:
```sudo installer -pkg xnumon-0.1.7.2.pkg -target /```. Please click **_OK_** when the GUI prompts
3) Download Xnumon configuration:
```wget https://raw.githubusercontent.com/ManasMahapatra/cuckoo-macOS/master/configuration.plist-default```
4) Move it to the configuration directory:
```sudo mv configuration.plist-default /Library/Application\ Support/ch.roe.xnumon/```

**Disabling System Integrity protection**

For DTrace ti work you must disable the System Integrity Protection. Please completely shutdown your system before executing the following commands:

1)```VBoxManage setextradata "${vmname}" "VBoxInternal/Devices/efi/0/LUN#0/Config/Vars/0003/Uuid" "7C436110-AB2A-4BBB-A880-FE41995C9F82"```

2)```VBoxManage setextradata "${vmname}" "VBoxInternal/Devices/efi/0/LUN#0/Config/Vars/0003/Name" "csr-active-config"```

3)```VBoxManage setextradata "${vmname}" "VBoxInternal/Devices/efi/0/LUN#0/Config/Vars/0003/Value" "bytes:$(echo -n '0x77' | xxd -r -p | base64)"```

**Pre-Snapshot Environment**

1) If you have added a cronjob for running the agent, hopefully it would be running over port 8000. You can check it out with ```lsof -i:8000```. If not, then please navigate to ```/Users/Shared``` and run the cuckoo agent manually.
2) Run the xnumon daemon: ```launchctl load /Library/LaunchDaemons/cuckoo.xnumon.plist```

### Configuring Cuckoo

Now as you are all set up with the Guest Machine it's time you configure cuckoo to work along the Machine. For the first step, take the snapshot of the guest machine:  ```sudo vboxmanage snapshot "macOS Mojave" take <snapshot_name>```

Head over to your cuckoo configuration directory. Over cuckoo.conf, set your ```machinery=virtualbox```. Now set up a static IP for you host machine. Make sure to give the same subnet as the Guest machine. After that add your IP-address to the result-server IP. _Change the port number in case you have already a service running over 2042, or leave it to default._

Now hed over to virtualbox.conf, set ```interface=<your_shared_adpater>```, ```machines=macOS Mojave```, ```label=macOS Mojave```, ```platform=darwin```, ```ip=<guest_machine_static_ip>```and ```snapshot=<snapshot_name>```


**_You are all set to go now. Fire up cuckoo web, load your sample and start analyzing!!!_**

