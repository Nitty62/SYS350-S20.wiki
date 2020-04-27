1. Open and read topology document.
2. On your Windows Server, navigate to Server Manager > AD DS > Active Directory Sites and Services.
3. Right click "Sites" and select "New Site".
4. Add all of the following sites listed in document.
5. Navigate to "Subnets" (drop down arrow under Sites) and add all corresponding subnets to their desired Sites.
6. Once completed, navigate to Server Manager's DNS section, and right click your DNS server, selecting "DNS Manager".
7. Right click the folder "Conditional Forwarders" and select "New Conditional Forwarder".
8. Type the domain name of your partner's domain, and then their IP address. Press enter, and click "ok".
9. Ensure your partner follows the same steps and procedures but with your IP address and domain name.
10. Turn off server firewall settings in "Local Server" tab. 
11. Navigate back to AD DS, and select "Active Directory Domains and Trusts".
12. Right click your server and select "properties", and then navigate to the "Trusts" tab. 
13. Select New Trust > Next > enter your parnter's domain name, and choose "Forest". Select two-way trust with only configuring your own side, enter a desired password, and then send the trust out. Your partner must do the same. Once both sides have done this, the two domains will be able to communicate. 
14. Using CMD, ping your partners trust, and you should see a response. Use nslookup command to confirm. 

Microsoft LAPS
Microsoft LAPS is a password manager tool that uses active directory to rotate and overlook passwords for local admins on windows systems. This requires admins to all use complex and unique passwords, making attackers unable to access entire networks if being successful in obtaining one admin's credentials. A basic overview of how to install and implement To LAPS into your own system:
1. Installation of Group Policy Client Side Extension on all management computers and computers being managed.
2. Update permissions in AD and add the schema extension via Powershell.
3. Configure group policy.