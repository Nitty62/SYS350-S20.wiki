1. SSH into ESXi Server using IP and credentials, if SSH is not enabled, navigate to ESXi webclient, go to "Hosts", "actions", "services", "Enable Secure Shell".

2. Once in ESXI Server via SSH, type "esxtop". Note/Document the outcome/what you are seeing, and what exactly it is.

3. Navigate to vCenter 6.5 and create a Host Profile. This is done initially by right-clicking your ESXi host, and selecting "Host Profiles", "Extract Host Profile". 

4. Navigate to Shortcuts, Host Profiles. Right click your host profile you extracted, and edit desired settings (5).

5. Update Host Profile (Uncheck every setting, and only select the ones that you are changing.

6. Attach Host Profile to ESXi Server to test for compliance/changes.

7. Upon Compliance, re-mediate and check host for changes!

----------------
1. Connect to vSphere
2. Select Host and navigate to View-Management-Host Profiles
3. Create new profile or edit existing 
4. Input data fields and changes to your choosing
5. Save settings
6. Navigate back to Host Profiles
7. Run "Get-VMhostProfile"
8. In CLI, specify what hosts you'd like to deploy the host profile to
