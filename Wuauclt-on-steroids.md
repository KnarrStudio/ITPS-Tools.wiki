The idea behind this is if you have to go to a system due to an issue with updates not being installed. You are going to have to do a few things to get them up to date.  

* The script should:
 ** Test to see if the client is waiting for a restart and restart if needed.
 ** After the restart, check status
 ** Check the client’s registry, open the HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\Results registry key. 
 *** Check _LastSuccessTime entry_ in the following subkeys to determine when updates were last detected, downloaded, and installed.
 *** Detect
 *** Download
 *** Install subkeys
 ** Find the Update server on the network, so it does not have to be put in by hand.  Next, verify that it is the same address that is in the Registry.  Then make sure that the workstation can "see" the _http://<WSUSServerName>/iuident.cab_ file, but not download it. 

### Module Functions:
* Test for updates
* Validate the Registry
* Delete and discover now
* Install the needed updates 
* Restart the machine 
* http(s) test to WSUS

### Module cmdlets:
* Get-UpdateStatus
* Get-UpdateRegistry
* Unregister-Update
* Register-Updates
* Install-Update
* Set-UpdateRestart
* Test-WSUSConnection


