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

4. Press <ENTER> to bypass IPv6 configuration - When asked about HTTP for the GUI, respond no (we want to use secure https)

`Select 2 again to configure the other Interface's IP Address`

1. Select 2 to pick the LAN interface - We are not using DHCP

2. Your LAN IP Address is 10.0.5.2.

3. You are using a 24 bit subnet mask

4. Press <ENTER> - You do not have an upstream LAN gateway (you are the gateway for the LAN).  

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

![image](https://user-images.githubusercontent.com/90567442/193127212-72557b86-0da6-416e-89bf-7bfc5a1dfef7.png)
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

    IP Address:  10.0.5.5

    Netmask: 255.255.255.0

    Gateway 10.0.5.2 (Make sure fw01 is running).

    DNS 10.0.5.2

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

1. Go to your DNS - right click on ad01-yourname 10.0.5.5 - select DNS manager

2. Find and expand the forward lookup zone for your new domain

3. Right click yourname.local and select "New Host (A or AAAA)"

4. Host = "fw01-yourname" - Fully Qualified Domain Name = "fw01-yourname.yourname.local." - ip address = "10.0.5.2" - check update PTR

`Reverse DNS`

1. In DNS manager right click "Reverse Lookup Zones" - new zone - use the default, but add a Network ID 10.0.5

2. Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties.

![image](https://user-images.githubusercontent.com/90567442/193126948-62641e19-3960-479e-a720-50ee442a3e70.png)

3. Refresh the view by hit the green icon at the top bar

`Create Named Domain Users on ad01`

1. On AD01, find the Active Directory Users and Computers option. - right click user folder - add a new User.

2. Full name = fist last (adm) - user logon name = fist.last-adm@fistname.local - pre-Windows2000 = "FIRST\"(all caps) - first.last-adm

![image](https://user-images.githubusercontent.com/90567442/193126653-0dc38555-d7e7-4d24-a0e3-29488be514ef.png)

3. Uncheck user must change password at next login.

4.  Right click new adm acct - add to group - object type = "Groups or Built..." - local = "yourname.local" object name = "Domain Admins"

5. Create a non-privileged account (Skip the addition to Domain Admins) for user first.lastname


`Preparing wks01 to join yourname.local`

1. Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records created earlier.

![image](https://user-images.githubusercontent.com/90567442/193130715-b15a73c0-7fb3-4e4d-bd11-1fba566a8c0e.png)

2. Quickly run "nslookup 10.0.5.2" - "nslookup fw01-fistname.firstname.local" - "ping fw01-fistname.firstname.local" "ping firstname.local"

`Joining WKS01 to your new domain`

1. System Properties - computer name - change - Change name to = "wks01-firstname" - member of domain = firstname

![image](https://user-images.githubusercontent.com/90567442/193134351-a2e4f68e-6044-4151-b0b5-4b757772f7e3.png)

2. For password use the one you created in AD01

3. Once welcomed into domain - restart

`Lab 3`

`Networking dhcp01`

1. Config dhcp machine to be the LAN and take a snapshot

2. default pass word: Centos | root | Ch@mpl@1n!22

3. set dhcp01 network settings to the following:

![image](https://user-images.githubusercontent.com/90567442/193421154-d4751219-dd3e-4695-aa3a-b3b1ad474e3f.png)

