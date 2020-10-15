Welcome to the Get-AllLogonTypes wiki!

This script was written in VSCODE with the "Better Comments" extension and is best viewed in that environment for comment highlighting etc.

# Example Screenshots
![example](https://github.com/Guyver1wales/Get-AllLogonTypes/blob/main/example.jpg)

![example3](https://github.com/Guyver1wales/Get-AllLogonTypes/blob/main/example3.jpg)

![example2](https://github.com/Guyver1wales/Get-AllLogonTypes/blob/main/example2.jpg)

# Context 
This script was written to help me audit a 20 year old domain that I had taken over that had not been kept up to date and had thousands of legacy user accounts and no documentation for what accounts required User Rights Assignments such as 'Log on as a batch job' and 'Log on as a service' etc.

# Customise the Script to your needs
## Servers to Query
Modify Line 54

There is an additional commented out option on line 60 to specify servers by name (for testing purposes etc)

## Modify location of servername-logonType.csv output files
Modify Line 80 $folderPath variable

## Modify the number of servers processed in parallel (System RAM dependant)
Modify Line 78 -ThrottleLimit value

## Modify the location of the final combined output .csv file
Modify Line 133 $outputPath variable

# Script Process 
This script in its default configuration queries every Windows Server in the domain and performs the following steps:
1. Queries the Security Event Log for all 4624 events
1. Creates a custom Object for each entry found and stores the following
1. Takes those results and filters them so that only unique entries remain
1. Outputs those unique results to a csv file called "servername-logonTypes.csv"
1. Imports all the content from all servers files and combines that into a final .csv file that contains everything.

# Notes 

## PowerShell Core v7
This script requires PowerShell Core v7 ONLY on the machine you run the script from.

This script is successful against Server 2008 R2, Server 2012/2012 R2, 2016 and 2019.

This script utilizes the **-Parallel** feature of PS7's ForEach-Object cmdlet.

Depending on your system RAM you can tune the **-ThrottleLimit** to process more servers in parallel. (Default **-ThrottleLimit** is **10**)

Typically, I have seen the child PowerShell processes take around 600-800MB per server but depending on the size of the Security Log and the number 4624 events I have seen child ps processes take upward of 4GB of ram to process a server.

## Processing Time
For testing this was tested against 275 domain servers all with a Security Event log size of 512MB, using a ThrottleLimit of 10.

**275 servers (512MB log) = 35 hours**

Average processing time per server = 76 minutes (again for a 512MB Security log size)

## Servers that cannot be remote queried using PowerShell
I have included an additional file that will create the same output .csv file for a server from a Security.evtx file if you have servers that cannot be remotely accessed with PowerShell.

Copy any Security.evtx files to your management workstation/server, create the output files and then run the main script. The main script will then skip those inaccessible servers as the file already exists.

# Windows Logon Types

https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624

Event ID 4624


0 - System - Used only by the System account, for example at system startup.

2 - Interactive - A user logged on to this computer.

3 - Network - A user or computer logged on to this computer from the network.

4 - Batch - Batch logon type is used by batch servers, where processes may be executing on behalf of a user without their direct intervention.

5 - Service - A service was started by the Service Control Manager.

7 - Unlock - This workstation was unlocked.

8 - NetworkCleartext - A user logged on to this computer from the network. The user's password was passed to the authentication package in its unhashed form. The built-in authentication packages all hash credentials before sending them across the network. The credentials do not traverse the network in plaintext (also called cleartext).

9 - NewCredentials - A caller cloned its current token and specified new credentials for outbound connections. The new logon session has the same local identity, but uses different credentials for other network connections.

10 - RemoteInteractive - A user logged on to this computer remotely using Terminal Services or Remote Desktop.

11 - CachedInteractive - A user logged on to this computer with network credentials that were stored locally on the computer. The domain controller was not contacted to verify the credentials.

12 - CashedRemoteInteractive - Same as RemoteInteractive. This is used for internal auditing.

13 - CachedUnlock - Workstation logon.
