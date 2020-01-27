Part 1:	
Detailed documentation on how you successfully completed this weeks lab. Fellow SYS350 students should be able to reproduce the lab using your documentation. (10 Points)
Log into your ESXI host using your credentials
Ensure server is running on NTP 
Download vCenter 6.5
Install vCenter 6.5 onto a Windows machine
Follow the launcher and chose desired options including server IP, NTP time, admin credentials, networking, etc.
Navigate to your vCenter host IP that was set during config
Add datacenter, cluster, and host (ESXI)
Ensure connectivity

(I should’ve taken more notes during the install in class as I am doing my tech journal afterwards, and I know I’m leaving a lot out that I cannot remember. I wrote a more in-depth process in part 2 below.)

Part 2:
Research and document an alternative method for completing this lab.  An additional 1-2 bonus points will be awarded (depending on complexity) for successful implementation and documentation of your alternative method.
Download vCenter 6.5 and deploy it based off which system you have
Follow the setup wizard
Choose “Deploy Appliance” and accept the terms and conditions/license agreement
Choose deployment type (PSC)
Choose/specify target (host, port, credentials)
Accept SSL cert
Name VM and set credentials
Choose deployment size and RAM size
Choose datastore
Configure network
Wait for install to complete
Click “continue” and chose “Stage 2 - Setup vCenter Server Appliance”
Set same NTP server as hosted on ESXI server
Configure SSO and credentials
Review configuration and network settings and confirm
Once install is complete, navigate to host IP (vCenter) and sign in with credentials set
Create new datacenter
Create new cluster
Set desired settings in setup wizard
Right click datacenter and select “add host”
Go through setup wizard and add your ESXI host information, accept defaults and enter credentials, and success!
