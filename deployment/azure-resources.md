## Azure Resource Deployment
# 1. Resource Group
A resource group named `RG-SOC-Lab` was created
in the UAE North region.

It was used to organise and manage all the
Azure resources associated with this project.

### Resource Group Overview
![Azure Resource Group](../Screenshots/ResourceGroupOverview1.png)
![Azure Resource Group](../Screenshots/ResourceGroupOverview2.png)
![Azure Resource Group](../Screenshots/ResourceGroupOverview3.png)

# 2. Log Analytics Workspace
A Log Analytics workspace named `LAW-SOC-Lab` was created in the UAE North region.

The workspace acts as a centralised repository for collecting and storing the Windows security events forwarded by the Azure Monitor Agent (AMA).

The workspace was configured using the Pay-as-you-go (Per GB 2018) pricing tier, where costs are based on the volume of data ingested.

It allows the collected data to be queried and analysed using Kusto Query Language (KQL).

### Log Analytics Workspace Overview
![Azure Resource Group](../Screenshots/LogAnalyticsWorkspace.png)
