# Introduction to feature   
 
You can create a S4/HANA Infrastructure Deployment on Azure with Azure Center for SAP solutions. Once a S4/HANA Infrastructure is deployed via ACS you could either install the SAP software on it via ACS or you could install it outside the ACS and later re-register the system. Creating the S4/HANA Infrastructure creates a VIS which will help you visualize, manage, and monitor your SAP systems using the capabilities offered by ACS. 

   

# Things to Note  

* Only S4/HANA Infrastructure deployment is supported in Standalone, Distributed (non-HA) and HA architecture modes.  

* Infrastructure deployment happens based on ABAP stacks. JAVA stack-based Infrastructure deployment is not currently supported. 

* Customer needs to bring their own subscription for deployment. 

* Currently the deployment is supported in East US, East US2, West US, North Europe, West Europe. 

* Only Linux OS is supported. 

* Only public SSH based authentication type is supported. 

* The network shall be pre-created by the customer before the infrastructure deployment in the same resource group where the system will be deployed. This involves the creation of VNeT, Application and Database Subnets, NSG, ASG, Route Tables, Firewalls NVAs, etc 

* The network shall have internet connectivity to do software installation later on via ACS. If the internet connectivity is not possible, whitelist the IP addresses for Points a, b, c, and d. You can skip this step if you don’t want to install software on infrastructure using ACS.

1. Whitelisting the Suse/Red Hat Endpoints 
* Whitelisting SUSE/Red Hat endpoints in azure will help to update OS packages during software installation. 
* If using SUSE OS for VMs, - whitelist the SUSE endpoints. Click Here to know how 
* If using Red Hat OS for VMs- whitelist Red Hat Endpoints. Click Here to know how 

2. Whitelisting the Storage Account  

* ACS creates a storage account in managed resource group [owned by ACS] which is used during SAP software installation. It is important for ACS to have storage access to do install error free. You can follow any of the below options to whitelist the storage account access 

> * Allow internet connectivity OR 
> * Configure storage service tag. Click Here to know how. OR 
> * Configure storage.region service tag in the region you are deploying the Infrastructure. Click Here to know how. OR 
> * Whitelist the region-specific IP address. Click Here to know how