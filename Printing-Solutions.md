## Overview
Original files used to rebuild print server from _paper_.

### Function
Creates printer ports
Creates printers
Shares printers
It runs from the **Temp\Printing** directory

### Suggested Run Command
`.\Add-PrintersAndShares.ps1`

### CSV Format
**Name,Datatype,DriverName,Location,PortName,PortAddress,PrintProcessor,Published,Shared,ShareName**

TestPrinter34,RAW,Microsoft Print To PDF,Downstairs,3.34_TestPrinter,192.168.3.34,winprint,1,TRUE,Test-Printer_34