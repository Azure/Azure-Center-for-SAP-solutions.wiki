# Creating Infrastructure Deployment  
1.	If the deployment fails, delete the old VIS which is in error state and recreate the infrastructure.
-	To delete a VIS, go to VIS overview page
-	On the top of the page, click the “Delete” button
![image](https://user-images.githubusercontent.com/8183601/157750462-0c595315-0790-42dc-9fff-59176b581311.png)

-	Deleting a VIS is a permanent action, it can’t be reversed
-	Deleting a VIS will delete the VIS, ASCS, APP and DB Instances attached to the VIS
-	Any azure physical resources such as Virtual Machines, Disks, NICs etc. will not be deleted
-	Once a VIS is deleted, you can re-register the SAP System via “Add” option on the ACSS Center
-	In the context pane, you can see the “VIS” along with the total count of Application Server Instance(s), Central Server Instance and Database Instance that will be deleted. 
![image](https://user-images.githubusercontent.com/8183601/157750484-5d3101ca-a5be-42a1-9391-db1bc3298350.png)

# SAP Software Installation
1. Software installation progress screen might show the Current step as Performing PreInstall Steps and remains there throughout the install process. 
* The fix is in progress for this issue and it will be resolved soon.

2. When software installation fails with any error, there is no retry option available for the user. The resources of this SAP system and the Virtual Instance for SAP solutions resource need to be deleted and a new system has to be setup starting with creation of infrastructure.

# ACSS Monitoring

1. While creating a new AMS resource, if you choose an RG which is different than the RG of VIS, then deployment will fail. Team is currently fixing the issue. After fix, you will be able to select any RG to create AMS resource. 

2. Health and status for HA systems is currently not working. Team is working to fix the issue. ETA 3/17.