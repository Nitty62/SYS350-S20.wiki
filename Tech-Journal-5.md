1. Navigate to your host ESXi in vCenter.
2. Navigate to configuration - storage - storage adapters.
3. "Add Software Adapter" - "Add software iSCSI adapter"
4. "Add Static Target Server"
5. "iSCSI Server: 192.168.3.57"
6. Port:3260
7. IQN(assigned by professor), click "OK"
8. "Rescan Adapter"
9. Datastore - Storage - New Datastore - Type (VMFS) - SYS350-LUN03 - VMFS 6 - Default (Next) - Finish
10. SYS350-LUN03 - New Folder - "Folder_Name_Here" - OK
