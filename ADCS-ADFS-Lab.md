ADCS
1. In server manager, select manage > add roles and features. Accept the first 3 page defaults, and then check the box for "Active Directory Certificate Services". Select Add Features. Accept all defaults and wait for the install to complete. A reboot is not needed for this install. 
2. Click the notification flag and then select "Configure the Active Directory Certificates Services on this server" prompt. 
3. Make sure to select a user that fits the listed requirements.
4. Select next, then check the "Certification Authority" box. Keep the default choice of Enterprise selected because we are on a domain. Keep going along with the defaults on the CA type page of Root CA. Create  a new private key. The defaults for the crypto options are fine, too.
5. The defaults for the CA name are fine to leave as well, but can be changed if desired. The defaults for validity period are also fine but can be changed too. Leave the database locations as defaults. Check summary and if all is correct then select configure. Close upon successful completion. 
6. Browse in the search bar of Windows for "Administrative Tools". Once here, select Certification Authority.
7. Drop down the arrow for your server, and right click certificate templates, selecting "Manage". Scroll down to "Workstation Authentication, and right click selecting "Duplicate Template". 
8. Select "General" tab. Give it a name, and a validity of 2 years. Select "publish certificate in AD" and the checkbox below it too.
9. Select "Security" tab, and choose Domain Computers with read, enroll, and autoenroll checked off as "allow". 
10. Select "Extensions" and click edit when highlighting "Application Policies". Click "Add" and select "Server Authentication", selecting OK after. Choose "OK" again, and then navigate to "Subject Name". Ensure "DNS name" is checked, hit apply, and then ok.
11. Close out of the Certificate Templates Console. Right click the Certificate Templates folder again, select new > Certificate Template to Issue. Select the one you just created from the list, and then select Ok. 
Configure Group Policy for Auto Cert Enrollment
1. Exit out of Certificate Authority and select "Group Policy Management" from Admin Tools.
2. Choose your domain, right click, and select "Create a GPO in this domain, and link it here..."
3. Name it, and hit ok. Right click it, and select edit. Computer Config > Policies > Windows Settings > Security Settings > Public Key Policies. Right click "Certificate Services Client - Enrollment Policy " and select properties. 
4. Enable the config model, and select apply then ok. Now choose Cert Services Client - Auto Enrollment at the very bottom, and select properties. Enable, check both boxes, apply, ok. Exit Group Policy Management Editor.
5. Right click your cert, and select enforced. Update your OU by right clicking and hitting "Group Policy Update". 
6. Ensure your computers have requested Certs by going back to Cert Authority and issues certificates. You should see certificates in there!
---------------ADFS---------------
1. Install Active Directory Federation Services the same way you installed ADCS through server manager roles and feautures. Accept all defaults, install, and close. 
2. Under notifications select "Configure the federation service on this server". Accept defaults until asked for SSL cert. 
3. When asked for the cert, navigate to start, and then type run. Open run, and enter "mmc". From the file menu select Add/remove Snap-in option. Select Certificates then Add >. Choose computer account. Keep defaults and click finish. Select "Certificates (Local Computer) under Console Root and click OK. 
4. Expand your cert, right click personal, all tasks, advanced operations, create custom request. Proceed with the wizard, and select "proceed without enrollment policy". Keep defaults, and click next. Click the drop down arrow on details, and select properties. Give it a name and description. Select subject tab when done. Change type to Common name. In the value field type the name of your ADFS and hit Add>. Do the same thing with the type changing to Organization. Do the same with Organization Unit. Do the same with Locality. Do the same with State. Do the same with Country. 
5. Click the private key tab. Under Crypto Service Provider select Microsoft RSA SChannel Crypto Provider. 
6. Make the key options key size length 2048. Make private key exportable. Apply, ok, next. 
7. Choose a file location and make sure it's base 64 formatted. Upon finishing, select certificate enrollment > certificates. Your cert should've been generated and should be listed here. 


At this point I spent about 3 hours trying to diagnose what my problem was. I was able to get Web Enrollment working, but once my cert was accepted and I tried to import it as the SSL certificate on Active Directory Federations Services Configuration Wizard, it wouldn't show up. I uninstalled, reinstalled, and restarted several times. I do not have the time to continue diagnosing this as I have other work remaining. I hope I can still get some credit for this as the entire ADCS install went perfectly.


What else is installed and configured when setting up ADFS? How do you think this is leveraged?
What is the purpose of Device Registration?
The purpose of Device Registration through ADFS is to faciliate workplace join, which allows users to register their devices so that they may be known entities within a domain. 
What is the KDC Root Key and how is it leveraged in ADFS?
KDC is the key distribution center. It creates and manages passwords for the gMSA. KDS shares a secret with other KDS instances within domains and the values change periodically within ADFS for increased security.
Why would you use a service account for ADFS and ADCS?
You would use a service account for increased security. They are used by services to make changes to the OS or configs, which also means less overhead for admins. 

 