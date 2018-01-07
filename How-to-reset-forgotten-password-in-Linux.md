# **How to reset forgotten password in Linux**

Initially turn on your laptop.
* When grub screen appears, press "**e**" button to edit the grub.
* Then grub edit screen appears, in that screen there will be one line which start with **linux** and ends with **ro quiet**.
* After **ro quiet** in that line, type "**init=/bin/bash**"
* Finally the line should start with **linux** and ends with **ro quiet init=/bin/bash**.
* Then save it by pressing **F10 button**.
* Then new terminal screen will appear. In that terminal type **mount -rw -o remount /** and press enter.
* After that, change your laptop login password by typing **passwd username** in that terminal screen and press Enter button to create a new password.
* Press Ctrl+alt+del, the system restarts and enter the new password and your back to normal
