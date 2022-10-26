********`Lab 1:`********

`Assign Interfaces on Firewall`

1. Firewall-Right click-edit-change network adapter 1 to WAN and make second network adapter to LAN
    All the other machines should stay on the LAN
    Make note of adapter 1's(WAN) MAC address and adapter 2's(LAN) MAC address

2. Power on Firewall and open web console

3. In terminal-"Enter an option" -1 - WAN = em0 and LAN = em1 (if asked for another interface-just hit enter)


4. If successful it should look like this- 

![image](https://user-images.githubusercontent.com/90567442/193042663-41d6aee1-509a-415a-b591-45906ff2e18e.png)

***


`Set Interface IP Address`

`Select 2 to Set interface IP Address`

1. Select 1 again to pick the WAN interface - Do not use DHCP for the WAN IPv4 address

2. You are using a 24 bit subnet mask

3. For the WAN, your upstream gateway is 10.0.17.2 - Use the gateway as your IPv4 name server as well - We will not be using IPv6, respond no when asked about DHCP.

4. Press ENTER to bypass IPv6 configuration - When asked about HTTP for the GUI, respond no (we want to use secure https)

`Select 2 again to configure the other Interface's IP Address`

1. Select 2 to pick the LAN interface - We are not using DHCP

2. Your LAN IP Address is 10.0.5.2.

3. You are using a 24 bit subnet mask

4. Press ENTER - You do not have an upstream LAN gateway (you are the gateway for the LAN).  

5. No DHCP - Press <ENTER> to bypass IPv6 configuration

6. Do not enable a LAN DHCP Server - Do not revert to HTTP

***

`Set up Local Admin Account`

1. Open lusrmgr.msc in wks01

2. Create a new user with your first and last name - Description = New Local Admin Acct - check Password never expires

3. Right click on your new user - go to properties - member of - object=group - location=wks01-NAME - object names=wks01-NAME\Administrators 

4. Select ok and then log out and log in

`Windows 10 - Work Station Set up`

1. Make sure the adapter is set to your LAN

2. Open File Explorer - Right-click on “This PC” - Click “Properties” - Click on “Change Settings” - Click “Change” next to “To rename this computer…” - Then type: wks01-yourfirstname - Check “firstname” to your real first name.

3. run whoami and hostname to make sure you're in your local account

4. Network Configuration - Ethernet - adapter - IPv4 - The follwing info should look this the photo below

![image](https://user-images.githubusercontent.com/90567442/193425170-21de1a32-e635-4614-9f69-37e629ae4af6.png)
***

`fw01 gui configuration`

1. Navigate to fw01's IP LAN IP address (bypass any certificate warning). - Type 10.0.5.2 in web browser in url search

2. pfsense - user = "admin" and password = "pfsense"

3. Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN

    System Wizard: General Information

    Hostname: fw1-yourfirstname

    Domain: yourfirstname.local

    Primary DNS: 8.8.8.8

    System Wizard:  Configure WAN Interface

    RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

    System / User Manager:  Set Root Password


***

`Lab 2:`

1. Make sure ad01 is on LAN for Network Adapter

2. Change admin password to whatever you want - This local password will end up being the Domain Administrator's password!

`Host and Network Configuration`

1. Open and start server manager- either config this way or the way in #2

2. Click the network icon in the bottom right of your screen and change the internet settings to the following:

    IP Address:  10.0.5.6

    Netmask: 255.255.255.0

    Gateway 10.0.5.2 (Make sure fw01 is running).

    DNS 10.0.5.

3. Select "yes" to discoverable option if prompted 

4. Reboot

`Network Checking`

1. Use powershell to run "whoami" and ping google.com to test external connectivity 

`Installing ADDS Role`

1. Open Server Manager - click "manage" in menu - select "Add roles and Features"

2. Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain 

3. Choose "restart" - select "yes" on the confirmation dialog

`Promoton`

1. Click the warning icon by the flag in the server manager

2. Click "Deployment Configuration" and then select "add new forest"

3. Root Domain Name = your first name.local

4. Enter a DSRM password

5. You'll see a DNS error, that's fine - click through to install and reboot

6. Log in as your domain administrator(name in all caps\Administrator), not your local administrator 

`DNS` You can check to see the change in the DNS server address - optional

`Adding a DNS Record`

1. Go to your DNS - right click on ad01-yourname 10.0.5.6 - select DNS manager

2. Find and expand the forward lookup zone for your new domain

3. Right click yourname.local and select "New Host (A or AAAA)"

4. Host = "fw01-yourname" - Fully Qualified Domain Name = "fw01-yourname.yourname.local." - ip address = "10.0.5.2" - check update PTR

`Reverse DNS`

1. In DNS manager right click "Reverse Lookup Zones" - new zone - use the default, but add a Network ID 10.0.5

2. Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties.

![image](https://user-images.githubusercontent.com/90567442/193425185-325a24c6-073e-4ee5-bfb2-b8cb31704ef0.png)

3. Refresh the view by hit the green icon at the top bar

`Create Named Domain Users on ad01`

1. On AD01, find the Active Directory Users and Computers option. - right click user folder - add a new User.

2. Full name = fist last (adm) - user logon name = fist.last-adm@fistname.local - pre-Windows2000 = "FIRST\"(all caps) - first.last-adm

![image](https://user-images.githubusercontent.com/90567442/193425214-c165fe51-19f8-4132-95ea-2ebf9c1ac7dd.png)

3. Uncheck user must change password at next login.

4.  Right click new adm acct - add to group - object type = "Groups or Built..." - local = "yourname.local" object name = "Domain Admins"

5. Create a non-privileged account (Skip the addition to Domain Admins) for user first.lastname


`Preparing wks01 to join yourname.local`

1. Set wks01's DNS to 10.0.5.6 (ad01's address), since our DNS has those 2 new A and PTR records created earlier.

![image](https://user-images.githubusercontent.com/90567442/193425241-6bfa096a-6abf-4d8c-84cc-e3bd0cf2ee5d.png)

2. Quickly run "nslookup 10.0.5.2" - "nslookup fw01-fistname.firstname.local" - "ping fw01-fistname.firstname.local" "ping firstname.local"

`Joining WKS01 to your new domain`

1. System Properties - computer name - change - Change name to = "wks01-firstname" - member of domain = firstname

![image](https://user-images.githubusercontent.com/90567442/193134351-a2e4f68e-6044-4151-b0b5-4b757772f7e3.png)

2. For password use the one you created in AD01

3. Once welcomed into domain - restart

`Lab 3`

`Networking dhcp01`

1. Config dhcp machine to be the LAN and take a snapshot

2. Log into root: default pass word: Centos | root | Ch@mpl@1n!22

3. Type command: "nmtui" (use arrow keys to navigate.) - change IPv4 from auto to manual - click hide to show and then change the settings 

4.. set dhcp01 network settings to the following:

![image](https://user-images.githubusercontent.com/90567442/193421154-d4751219-dd3e-4695-aa3a-b3b1ad474e3f.png)

lastly make sure there is an "X" in the automatically connect option

5. Navigate back to menu and change hostname and hit ok and then back to menu and then hit "quit"

6. type command in terminal: "systemctl restart network"

7. Exit and then get back into root

`Adding a privileged user`

1. Type command: "useradd "firstname"" - type command: "passwd "firstname"" and then set your new password

2. Type command: "usermod -aG wheel "firstname"" - then exit and log in with your new user in terminal 

3. ping google.com, ad01, and fw01 t test if you did it correctly

`DNS` - Add A and PTR records for dhcp01 to the DNS configuration on ad01.

1. Go to your DNS - right click on ad01-yourname 10.0.5.6 - select DNS manager

2. Find and expand the forward lookup zone for your new domain

3. Right click yourname.local and select "New Host (A or AAAA)"

4. Host = "dhcp01-yourname" - Fully Qualified Domain Name = "dhcp01-yourname.yourname.local." - ip address = "10.0.5.2" - check update PTR

`Reverse DNS`

1. In DNS manager right click "Reverse Lookup Zones" - new zone - use the default, but add a Network ID 10.0.5

2. Create a new PTR record from the A record of dhcp-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying dhcp's properties.

![image](https://user-images.githubusercontent.com/90567442/193421989-9ba19a28-eb9d-4cb4-b010-e05ff57533d9.png)

3. ping -n 1 dhcp01-rubeus to test if it worked

`Remote Access from ad01`

1. Type command in terminal: "ssh firstname@dhcp01-firstname"

2. Type: "mkdir sys255" enter "cd sys255/" enter "pwd" enter "sudo yum install tree" enter - input password

3. When installation is complete exit ssh if you want/ we need to re-ssh right back in to install dhcp services

`Lab 4`

1. ssh from ad01 to dhcp01

2. login as yourfirstname user("janelle") - input password

3. Type command: "sudo yum install dhcp"

4. Type "y" for yes -  and stay in the terminal

`Configuring DHCP Services`

1. Type: "sudo -i" and input password

2. Type: "vi /etc/dhcp/dhcpd.conf" enter

3. Enter the following into your new file below the comments (# denotes a comment).  Change the domain-name to yourname.local.

![image](https://user-images.githubusercontent.com/90567442/193422799-e2b129f8-5102-4987-afb7-04f4c485253e.png)

4. When down save and quit by hitting escape and typing :w - enter - then hit escape again and type :quit or :quit! 

`Starting DHCP Services`

1. Make sure you're in root and then type the command: "systemctl start dhcpd" enter - stay in the same terminal

`Enabling the service to start at boot.`

1. While in root type: "systemctl enable dhcpd"

`Configuring the Firewall to allow incoming DHCP requests`

1. (root)Type command: "firewall-cmd --list-all" 

2. "firewall-cmd --add-service=dhcp --permanent"

3. "firewall-cmd --reload"

4. "firewall-cmd --list-all" - the services section should look like this now:

![image](https://user-images.githubusercontent.com/90567442/193423391-62951be5-73a9-4b90-900a-f7bbbdbda9d9.png)

5. Exit root and then exit again

`Windows 10 DHCP Client`

1. As a privileged user, you will now re-configure networking on WKS01 to use dynamic addressing rather than static addresses.

2. Go to ethernet settings - change adapter - properties - click on IPv4 -  click "obtain an IP address automatically" - and DNS automatically

![image](https://user-images.githubusercontent.com/90567442/193423589-32fb9ade-97e8-444d-831e-6b2f8d5e8d02.png)

`Changing the Lease Time`

 In order to change this you must enter your vim file for DHCP config and then type the two lines "default-lease-time 3600;" next line "max-lease-time 14400;".

1. ssh into ad01 ("ssh firstname@dhcp01-firstname")

2. Type: "sudo -i" and input password

3. Type: "vi /etc/dhcp/dhcpd.conf" enter

4. Enter the following into your new file -  "default-lease-time 3600;" next line "max-lease-time 14400;" - place these lines below the other info

![image](https://user-images.githubusercontent.com/90567442/193425140-348e3ccb-ded1-4168-b12d-b26824dbc3fb.png)


`Lab 5`

I don't think he wants us to do week 5, but if he does or you feel like you want to, here's the link to the lab:

https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit






