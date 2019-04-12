# Power On/Off Procedure
This module automates the shutdown and power-on procedure.  
Using either a Menu or a switch to shutdown the entire system, from servers to ESX boxes.  It will use a csv file to select the order that the shutdown happens and whether there needs to be a snapshot or service stopped before shutdown.  The csv will have columns for server name, service, and anything that might need to be done prior to server shuts down.

## Requires
PowerCLI and the understanding of vCenter

## Suggested Run
Invoke-PowerProcedureProcess -Shutdown All
Invoke-PowerProcedureProcess -menu
Invoke-PowerProcedureProcess -shutdown DFSR
Invoke-PowerProcedureProcess -Power On

## CSV Format
Servername,ServiceName,Snapshot
FileServer,DFSR,Yes


