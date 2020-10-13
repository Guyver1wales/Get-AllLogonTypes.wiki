Welcome to the Get-AllLogonTypes wiki!

# Context 
This script was written to help me audit a 20 year old domain that I had taken over that had not been kept up to date and had thousands of legacy user accounts and no documentation for what accounts required User Rights Assignments such as 'Log on as a batch job' and 'Log on as a service' etc.

# Usage 
This script in its default configuration queries every Windows Server in the domain and performs the following steps:
1. Queries the Security Event Log for all 4624 events
2. Creates a custom Object for each entry found and stores the following

**ComputerName**

**LogonType**

**SecurityID** of the logging on User/Computer

**AccountName** of the logging on User/Computer

**AccountDomain** of the logging on User/Computer

3. Takes those results and filters them so that only unique entries remain
4. Outputs those unique results to a csv file called "<servername>-logonTypes.csv"
5. Imports all the content from all servers files and combines that into a final .csv file that contains everything.

# Notes 
This script requires PowerShell Core v7
This script utilizes the **-Parallel** feature of PS7's ForEach-Object cmdlet.

Depending on your system RAM you can tune the **-ThrottleLimit** to process more servers in parallel. (Default **-ThrottleLimit** is **10**)

Typically, I have seen the child PowerShell processes take around 600-800MB per server but depending on the size of the Security Log and the number 4624 events I have seen child ps processes take upward of 4GB of ram to process a server.

