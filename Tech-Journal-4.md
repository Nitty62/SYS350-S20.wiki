1. Take ESXi Server, and boot it up using USB with ESXi desired version

2. Configure networking on ESXi Server, using provided IP from instructor. Turn off IPv6 Networking, and make sure all configurations are correct. Set credentials. Most other configs are left to default. Reboot server, make sure you have connectivity.

3. Rack server.

4. Ensure connectivity to racked server by navigating to IP address.

5. Configure a cluster in vCenter. This can be done by navigating to the data center, right clicking, and selecting "New Cluster".

6. Enter desired name for Cluster.

7. Accept defaults, and finish creation.

8. Add both hosts to cluster. If your new ESXi server is not already added to your vCenter (which it most likely is not yet) then add it now, and then add it to the cluster. 

9. Configure a Distributed Networking Switch by navigating back to the data-center. Right click, and select "Distributed Switch - New Distributed Switch".

10. Give a name to the switch, and click next.

11. Choose the switch version and select next.

12. Choose desired settings for your environment on the "edit settings" page. 

13. Create default distributed port group, and add + configure VLANs (10, 20, 40, 60) to Distributed Switch.

14. Ensure the Switch is functioning on the proper Network Interface Card, and that all VLANs are functioning. 

15. Ensure hosts are under cluster.