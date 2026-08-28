For this lab assignment I explored setting up Pfsense firewall and configuring VLAN and WAN in my firewall and workstation. First I made sure the firewall and workstation was assigned to the correct WAN and VLAN with corresponding MAC addresses. Next I assigned the interfaces in my fw01 as well the interface IP address following the steps in the assignment. 

In my workstation, I began by changing the hostname. Then I went into control panel, click on ethernet then to IPv4 to which I configured the IP address and DNS server. Using the IP of the DNS server, it brought me to pfsense, which I logged in and changed the hostname, domain and the primary DNS(google). I followed the instructions provided in the lab. 

From my fw01 I pinged champlain.edu.

On wks01, I used powershell to run the given command lines: hostname, whoami, ipconfig /all to make sure I have the right information. 

I gained to access to the Champlain college website using my workstation. Then I ran the tracert command against champlain.edu with 3 hops displayed.  
