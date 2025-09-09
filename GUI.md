# GUI



The implementation of the GUI is to allow for quick switching, providing easy shutdown, reboot, and server switching via dropdown.


<img width="693" height="547" alt="Screenshot 2025-09-08 172845" src="https://github.com/user-attachments/assets/1670c796-600b-4369-963f-961a0658baca" />




The GUI, created via the tkinter module, is designed to provide some ease of access and unity within the program. Of course, the functions could all be reached via manual file searching and with terminal scripts, however I wanted a more convenient method for users.

Start/Stop buttons - Sends start / stop commands to the server, automatically saving the server on stop. 

Server Select Dropdown - allows user to choose from their list of server options, with automatic detection of some games based on the file name of the server program

Open File Directory - opens the file directory, allowing user to quickly access their server's config files or swap out game server programs

Refresh Files - Clicking this button refreshes the dropdown server-select menu, if any changes have been made in the file directory.

Command Line - Typing here allows you to directly access the minecraft server's console, from the gui

Memory Slider - Lets user choose how much ram should be allocated to the server process before startup
