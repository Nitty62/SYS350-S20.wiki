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

 