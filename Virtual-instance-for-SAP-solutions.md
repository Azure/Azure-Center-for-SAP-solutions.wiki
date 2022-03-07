# Introduction to feature   

Virtual Instance for SAP (VIS) is the logical representation of an SAP System in Azure. Every time you create a new SAP System via “Microsoft Azure Center for SAP Solutions” (ACS) or register an existing SAP System on Azure to ACS, a VIS is created. Each deployment/registration has its own SID, and it is registered as a VIS.   

As represented in the figure below, a VIS consists of an ASCS instance, a Database Instance and an (or multiple) Application Server Instances. Each instance can contain one (or more) associated virtual machines. A VIS will therefore have the metadata for the entire SAP System. 

![Please reach out to your PM buddy of image doesn't load](https://github.com/Azure/Azure-Center-for-SAP-solutions-preview/blob/main/VIS_Concept.jpg)
