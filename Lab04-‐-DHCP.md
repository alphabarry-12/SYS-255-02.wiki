Overview: Install PuTTY and configure it on dhcp01.yourname.local

Before doing anything in this lab, make sure lab 3 is done. 

Step 1:
-Log into your ad01 server
-On Server Manager -> Local Server -> locate "IE Enhanced Security Configuration" and turn it off just on the administrator though.
-On a web browser, download PuTTY 64-bit x86 installer
-Configure Host name  and Saved Sessions to "dhcp01-yourname" -> Load and press enter
-log in as your dhcp01 account

Step 2: 
-run the following command: "pwd && hostname && whoami"
-followed by the command: "sudo dnf install -y dhcp-server"
-run sudo -i to access root
-"cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcp.conf.bak"
-"sudo vi /etc/dhcp/dhcpd.conf"
-type "i" to edit and enter the following information in the lab instructions carefully
-type ":wq" to quit and save your work

Step 3: Starting DHCP
-run "systemctl start dhcpd"
-followed by "systemctl status dhcpd"
-Then enable dhcp by "systemctl enable dhcpd"
-Next, configure the firewall: "firewall-cmd --list-all"
-Add dhcp service permanently: "firewall-cmd --reload"
-Reload the firewall configurations: "firewall-cmd --reload"
-Double-check: "firewall-cmd --list-all"
-type "exit" and "exit" once again

Step 4: Windows 10 DHCP Client
-Log back into your wks01 server as your adm account
-On the search bar, type: "ncpa.cpl" -> Ethernet ->Properties ->IPv4
-Select the option: "Obtain an IP address automatically" and "Obtain DNS server address automatically" and press ok.

Deliverable 5:
-DHCP Relay Agent: This device forwards DHCP broadcast packets between clients and servers on different subnets
-DHCP Inform: This is used by a client that already has an IP address to request additional local configuration parameters like DNS from the DHCP server. 
-DHCP Decline: This message get sent by a client when it determines that the assigned IP address is already in use on the network (ARP). Wireshark use this message to notify the server that the IP address is invalid. 
