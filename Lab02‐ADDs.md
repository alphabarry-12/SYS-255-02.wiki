Overview: For this lab we explored DNS through Server Manager and configuring DNS record in our server by adding hosts and zones. Installed ADDS Role, which we created new users one being an admin account. From there, we setup wsk01 to join our personal domain. 

Step 1: 
- Before doing anything in this lab make sure lab 1 is completed and that Wks01 is able to ping champlain.edu
-Login to Proxmox, hover over to your ad01 server. In the hardware section(Network Device) make sure to set the bridge to your personal LAN.
-Hover over to the console and sign in using the default username/password in canvas.
-Once you've signed in, Server Manager will automatically open up. At the bottom right of your screen click on the computer icon and "Network and Internet settings", which will prompt you to the settings where you would click on "Network and Sharing Center" -> Ethernet -> Properties -> IPv4
-Manually input the IP address: 10.0.5.5, Netmask: 255.255.255.0, Gateway: 10.0.5.2, DNS: 10.0.5.2
-Click "yes" when the network setting pop up
-Make sure to set the computer name to ad01-firstname
-Reboot the PC
-Afterwards, open up PowerShell/CMD. Write out the command "whoami" to show the name has changed. Then ping google.com to check DNS is working. 

Step 2: Installing the ADDS Role
- Hover over to Server Manager, on the top-right click "Manage" ->Add Roles and Features. Continue through the installation leaving it default. Once you get to Server Roles, click "Active Directory Domain Services" ->Add features, continue on leaving the rest as it is. But on the "confirmation" part make sure to click "Restart the destination server automatically if required". 
-Click "yes" on the pop up and then install.

Step 3: Promotion
-On the Server Manager, you would see a yellow triangle, click on it ->"Promote this server to a domain controller"
-Create a new forest: Select "add a new forest" -> below it input "yourname.local" -> Enter a DSRM password(used to recover the directory in case of error)
-Allow the Default NetBIOS, basically your name in all caps
-Move forward leaving the rest as it is. 

Step 4: 
-When you've rebooted the computer, you'll log back in as the Domain Administrator. Also, the DNS server will change to 127.0.0.1 which is for the ad01 server.
-To add the DNS server, click on the DNS tab and right-click on your server
-Select ad01-firstname.firstname.local -> Forward Lookup Zones -> right-click firstname.local -> "New Host"
- Enter the following information: host: fw01-firstname, Fully Qualified Domain Name: fw01-firstname.firstname.local, IP: 10.0.5.2, select "Create an associated pointer record"
-Right-click on Reverse Lookup Zones -> "New Zone"
-Set the Network ID as: 10.0.5.x and then go through with default options
-Right-click on ad01-firstname -> Properties
-Uncheck "Update associated pointer record", apply it, recheck it, apply once again. Do the same for fw01.
-In order for it to show up in your reverse lookup zone refresh it.

Step 5: 
-Select AD DS -> right-click the server -> Active Directory Users and Computers
-Select firstname.local -> right-click Users -> New -> User
-Input the following: yourfirstname, yourlastname, fullname (adm), user logon name as: firstname.lastname-adm
-Create a password -> uncheck "User must change password at next logon" & check "Password never expires"
-Right-click on the adm-user -> Add to a group -> write "Domain Admins" -> select Check Names
-Add a non-privileged user

Step 6: 
-Log in to wks01 and set the DNS to 10.0.5.5
-Open up Powershell/CMD and test out the following: hostname. whoami, ping fw01-firstname, nslookup 10.0.5.2, nslookup fw01-firstname.firstname.local, ping fw01-firstname.firstname.local, ping firstname.local
-Change the name of the domain: open up control panel -> System and Security -> System -> "Rename this PC" -> "wks01-firstname' -> domain: firstname
-You'll be prompted to sign in with your adm account you've created earlier, sign in and restart wks01
-Now you're part of the domain



