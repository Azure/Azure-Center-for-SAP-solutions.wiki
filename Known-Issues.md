# Creating Infrastructure Deployment  
1.	If the deployment fails, delete the old VIS which is in error state and recreate the infrastructure.
-	To delete a VIS, go to VIS overview page
-	On the top of the page, click the “Delete” button
![image](https://user-images.githubusercontent.com/8183601/157750462-0c595315-0790-42dc-9fff-59176b581311.png)

Some general points to Note about deleting a VIS
-	Deleting a VIS is a permanent action, it can’t be reversed
-	Deleting a VIS will delete the VIS, ASCS, APP and DB Instances attached to the VIS
-	Any azure physical resources such as Virtual Machines, Disks, NICs etc. will not be deleted
-	Once a VIS for which both infrastructure was deployed and SAP was installed is deleted, it is still possible to re-register the SAP System via “Add” option on the ACSS Center Hub
-	In the context pane, you can see the “VIS” along with the total count of Application Server Instance(s), Central Server Instance and Database Instance that will be deleted. 
![image](https://user-images.githubusercontent.com/8183601/157750484-5d3101ca-a5be-42a1-9391-db1bc3298350.png)

# SAP Software Installation
1. Software installation progress screen might show the Current step as Performing PreInstall Steps and remains there throughout the install process. 
* The fix is in progress for this issue and it will be resolved soon.

***

2. When software installation fails with any error, there is a retry option which can be enabled for customer on request. To request the feature, please raise a github request. Before retrying installation using this link, please make sure all the errors have been fixed and infrastructure has not been changed

***

**3. _Installation Error_**

**SAP Install Error Message**

_AnsibleTaskExecutionFailed_
_The ansible task 'roles-sap/5.0.1-scs-ha-install : ERS Install: SAPInst' has failed on host <host>._
_Possible Causes: non-zero return code_

OR

_AnsibleTaskExecutionFailed_
_The ansible task 'Execute hdblcm on <dbhost>' has failed on host <dbhost>_
_Possible Causes: non-zero return code_

OR

_AnsibleTaskExecutionFailed_
_The ansible task 'roles-sap/5.0.1-scs-ha-install : RESCUE - SCS HA Install: - SCS - Assign ownership' has failed on host <scsvmHostname>_


**Possible Causes**
Transient Issue

**Recommended Fix**
-	Retry the install from portal
-	If the issue persists, delete the VIS and create the infrastructure again and try the installation.


***

**4. _Installation Error_**

_**SAP Install Error Message**_
_The ansible task 'roles-os/1.3-repository : 1.3 Repository - Check that zypper repos are registered' has failed on host<>._

**Possible Causes**
This can happen if SUSE IP address is not whitelisted in NSG/Firewall for the app and DB subnets.

**Recommended Fix**
-	Whitelist SUSE IP addresses. You can follow the steps here. 4.1 Creating Infrastructure Deployment · Azure/Azure-Center-for-SAP-solutions-preview Wiki (github.com)
-	Retry the install from portal
-	If the issue persists, delete the VIS and create the infrastructure again and try the installation.


***

**5. _Installation Error_**

_**SAP Install Error Message**_
_The ansible task 'roles-os/1.4-packages : 1.4 Packages: - Update OS packages: REDHAT-8' has failed on host <>._

**Possible Causes**
This can happen if RedHat IP address is not whitelisted in NSG/Firewall for the app and DB subnets.

**Recommended Fix**
-	Whitelist SUSE IP addresses. You can follow the steps here. 4.1 Creating Infrastructure Deployment · Azure/Azure-Center-for-SAP-solutions-preview Wiki (github.com)
-	Retry the install from portal
-	If the issue persists, delete the VIS and create the infrastructure again and try the installation.


***

# ACSS Monitoring

1. While creating a new AMS resource, if you choose an RG which is different than the RG of VIS, then deployment will fail. Team is currently fixing the issue. After fix, you will be able to select any RG to create AMS resource. 

2. Health and status for HA systems is currently not working. Team is working to fix the issue. ETA 3/17.