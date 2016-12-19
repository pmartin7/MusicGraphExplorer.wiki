## Create an Azure VM (Windows Server A1)
* Directly on the Azure management console
* access info available in OneDrive

## Install Neo4j
* Connect to the Azure VM from portal.azure.com
* From the Azure VM, download neo4j on the VM from http://neo4j.com
* Run the Neo4j Windows installer
* Copy the snapshot of the graph db from OneDrive to the Azure VM
* from the Azure VM, open Neo4j, and start the service using the folder of the snapshot you downloaded (e.g. 'C:\Users\mgdb\Documents\Neo4j\default.graphdb' )
* Go on http://localhost:7474, connect using your test user name and password, and verify that all works as expected