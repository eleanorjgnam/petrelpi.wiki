# Screens for Remote Launch
If starting the scripts via SSH, a screen is required or the program will stop when the connection is closed.

## Using a Screen
<i>Eleanor note: the package "screen" may need to be installed. Type `sudo apt-get install screen`
1. In a terminal, `screen`.  The screen page will now show up in the terminal
2. Start the script
3. Leave the screen with `ctrl + A`, then `D`
4. See which screen is currently active by using `screen -ls`
5. Resume a screen with `screen -r ####` where #### is the number shown after the last command
6. Close a screen with `ctrl + A`, `k`, then `y`

## Running Python Script
1. In a new terminal or in the screen, activate the virtual environment with `source birdcameravenv/bin/activate`
2. run the python script with `python petrelpi/<name>.py` where <name> is the name of the file name