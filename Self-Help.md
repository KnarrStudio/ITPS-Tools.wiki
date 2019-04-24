## Overview
How often have you received a call where the user at the other end of the says "The Internet is down!".  
You try to walk them through a ipconifg > ping session, only to have to walk or drive to the user's office just to find out they are in Airplane mode.  

Scripts like this and others are what **Self Help** is about.  

## Current Scripts
* `Compare-Folders.ps1` - Compare two folders
* `Repair-FolderRedirection.ps1` - Repair Folder Redirection on a local machine and copy the local files to the redirected location.
* `SelfHelpTroubleshooting.ps1` - This is a work in progress
* `Test-TheInternet_NetworkTroubleshooting.ps1` - Used to diagnose issues with your network connection.

## Who is it for
The purpose of this is to be able to get the user at the desktop to give more information Than they would normally give.  

## Function
- What it does:
This looks at the local system and identifies the NICs.  If the NIC is **Connected** then it finds the gateway of that NIC and attempts to ping it.

- Output
It is a simple output to the screen:
`Able to see the Gateway: True`

## Example
`Test-TheInternet_NetworkTroubleshooting.ps1` -ScreenOnly

## Future versions
1. More information that can be read by the user either on the console or to a new notepad file
2. Trace Route
3. Computer Name
4. Username
5. Domain
6. DNS
7. Check for 169. IP Address
8. Verify DHCP is on
9. Possibly set an IP Address and ping the DHCP server.
10. Ping a range of servers that it knows about.  Maybe from NBTSTAT?
11. Outputs to console and generates a report unless the '-ScreenOnly' switch is on.
12. Displays last reboot time
13. Are Updates pending?

## Link
[https://github.com/KnarrStudio/ITPS-Tools/tree/master/Self-Help](https://github.com/KnarrStudio/ITPS-Tools/tree/master/Self-Help)