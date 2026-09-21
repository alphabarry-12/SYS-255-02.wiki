Step 1: DHCP Configuration
-On your dhcp server, click on Hardware and change the Network device to your LAN
-Log in user the default username and password on Canvas
-Run the command "sudo ntmui" -> "Edit a connection" -> "wired connection"
-On IPv4 change it to "manual" -> "show" and then set the following info: IP: 10.0.5.3/24, Gateway: 10.0.5.2, DNS: 10.0.5.5, search domain: firstname.local
-Go back to the menu and set system hostname to dhcp01-firstname and then exit nmtui

Step 2: Add a user
-Write out "sudo adduser yourname"
-Password: "sudo passwd firstname"
-Give the user admin privileges by: "sudo usermod -aG wheel firstname"
-Make sure you got it by writing the command: "id firstname" and then exit
-Now log back in with the new profound user.
-Ping -c1 google.com, 10.0.5.5, 10.0.5.2

-Log in to your ad01 server, in Server Manager click on the DNS tab -> right-click on the server -> DNS Manager
-Select Forward Lookup Zones -> right-click firstname.local -> New Host and then enter the following: host: dchp01-firstname, IP: 10.0.5.3, select "Create an associated pointer record"
-When you hover to Reverse Lookup Zone, the new host you just created should show up there. 

-Log in your wks01 server and ping your dhcp server followed by: "ping -n 1 dhcp01-firstname"

Step 3: Remote Access from ad01
-In my wks01 open Powershell/CMD run the following command: hostname, ssh yourname@dhcp01-yourname

-Step 4: Getting around and sudo
-Log back into your dhcp server and run the commands instructed in the lab providing screenshots. 

Step 5: New Linux commands
-"head -n [X] [filename]": shows the first x lines of a file
-"tail -n [X] [filename]": shows the last x lines of a file, this is very useful for reading logs
-"wc -l [filename]": counts the number of lines in a file