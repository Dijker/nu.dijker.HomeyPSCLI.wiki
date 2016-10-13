Basic Commands:

Import the Module and Connect Your Homey, 
`Import-Module HomeyPSCLI
Connect-Homey
Get-HomeyPendingUpdate -Verbose`

Connect-Homey works with the previous configured Homey (IP, Bearer, ExportPath) when run with a -WriteConfig at that time
No need to enter these values again. 
![Screenshot](https://cloud.githubusercontent.com/assets/12412734/19354688/eb706814-9167-11e6-8544-453717a2e33d.png)

Install the Update with 
`Get-HomeyPendingUpdate -Verbose -InstallPendingUpdate`

![Screenshot](https://cloud.githubusercontent.com/assets/12412734/19354577/8fbfd522-9167-11e6-9f8d-4264eb7ac182.png)
