# GUI



The implementation of the GUI is to allow for quick switching, providing easy shutdown, reboot, and server switching via dropdown.



<img width="696" height="500" alt="wiki" src="https://github.com/user-attachments/assets/3e219c3e-c237-4e85-8be9-4d19f1e2df27" />


The GUI, created via the tkinter module, is designed to provide some ease of access and unity within the program. Of course, the functions could all be reached via manual file searching and with terminal scripts, however I wanted a more convenient method for users.

Start/Stop buttons - Sends start / stop commands to the server, automatically saving the server on stop. Compatible with RCON

Server Select Dropdown - allows user to choose from their list of server options, with automatic detection of some games based on the file name of the server program

Open File Directory - opens the file directory, allowing user to quickly access their server's config files or swap out game server programs

Enable RCON - If your server is configured for RCON usage, checking this box will open a window, allowing you to type in your server's IP, Port, and Password for remote access via mineSwap GUI

Refresh Files - Clicking this button refreshes the dropdown server-select menu, if any changes have been made in the file directory.

Command Line - Typing 
