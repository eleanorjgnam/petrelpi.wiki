# Setup the Raspberry Pi
Refer to the _Getting Started_ guide by Raspberry Pi for the installation of the operating system.  
Recomendations:
1. Use the Imager, https://www.raspberrypi.com/documentation/computers/getting-started.html#raspberry-pi-imager
2. Set the network to one can can be used both during the assembly and in the field
3. If multiple devices will be created, each one should have a different name

<i> Eleanor note: It seems necessary to, on the initial setup, plug the pi into a screen, keyboard, and mouse, and make sure it connects to the hotspot network. Then, go into the settings for the hotspot network, and change the settings to it automatically connects with priority 1. It may also be necessary to go into the Pi configuration menu and turn the V2C port and I2C port on. </i>

# VSCode
Visual Studio Code, https://code.visualstudio.com, will be used to control the Pi from a computer since it works on Windows, Linux, and MAC.
## Configuring the SSH connection
1. Open VS Code and, on the left toolbar, open the _Extensions_ tool

<img width="477" height="308" alt="image" src="https://github.com/user-attachments/assets/6da2f507-a41d-4316-838d-4d69b593c42a" />

2. Search _remote_ and install _Remote - SSH_ by Microsoft

<img width="408" height="556" alt="image" src="https://github.com/user-attachments/assets/a8ec2ef2-826f-4ab0-83f6-091d7842ff60" />

3. The _Remote Explorer_ tool should now appear.  Open it and click on the **+** next to _SSH_ to create a new connection.

<img width="468" height="369" alt="image" src="https://github.com/user-attachments/assets/5b53aad1-ac7e-491a-9816-d51304a45d93" />

4. In the pop-up at the top of the page, enter \<user>@\<device>.local where <user> is the name of the user given during the Pi setup, and <device> the name of the Pi

5. The device will be added underneath the _SSH_.  The connection can be opened by pressing either button.  When prompted, set the device as Linux, and enter the password for the user.

6. When the connection is established, open the _Explorer_ in the left toolbar and set the folder as _/home/\<user>_

<i>Eleanor Note: These steps are best done at home, where the phone hotspot can access internet via the phone's WiFi connection. Rather than using the "+" button under the remote menu, it may be easier to press cntrl + shift + p, then search "connect current window to host" under the menu that comes up.

Still testing, but it may be necessary to first ssh into the Pi via terminal in order to register the ssh fingerprint. </i> 
# Downloading the Code
1) Open a new terminal by selecting _Terminal\>New Terminal_ in the top bar
2) Use `git clone https://github.com/eleanorjgnam/petrelpi.git` to import the code

# Setting up the Real Time Clock (RTC), the USB, and the Shutdown Button
1) in the same terminal, ``cd petrelpi/install``
2) set the scripts as executable

``chmod +x RTC_setup.sh``

``chmod +x usb_config.sh``

``chmod +x shutdown_button_config.sh``

3) Execute each script.  Follow the instructions when they appear in the terminal

``bash RTC_setup.sh``

``bash usb_config.sh``

``bash shutdown_button_config.sh``

4) make sure everything is configured properly by executing `sudo reboot`

NOTE: If multiple USB keys are used, plug them in one by one and run the `bash usb_config.sh` to make sure they are all good.  Only follow the last step for the first one, the others will be copies and therefore do not need changes in the settings

# Creating the Virtual Environment
1) in a new terminal, ``cd petrelpi/install``
2) set the script as executable ``chmod +x venv_config.sh``
3) execute the script `bash venv_config.sh`