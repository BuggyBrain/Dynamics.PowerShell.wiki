Welcome to the Dynamics.PowerShell wiki!

List of powershell scripts to expedite some Dynamics 365 Customer Engagement/CRM activities 

Please note that right now script has deployment region mentioned as APAC. You can either replace APAC with your region or you can remove "-DeploymentRegion APAC " from script to make it region agnostic (though it will make initial connection process a bit slower)

To user powershell scripts there is a related csv file, modify it as appropriate.

* AddUserToTeam
Description
To add users to specified team 
Usage
`>Import-Module -Name .\AssignRoleToUser.ps1`
`>Add_User2Team -OrgName <Orgnaization Name>`


* AssignRoleToUser
Description
To add users to specified team 
Usage
`>Import-Module -Name .\AssignRoleToUser.ps1`
`>Assign-RoleToUser -OrgName <Orgnaization Name>`

* ChangeUserBU
Description
To add users to specified team 
Usage
`>Import-Module -Name .\ChangeUserBU.ps1`
`>Change-UserBU -OrgName <Orgnaization Name>`

* CreateTeam
Description
To add users to specified team 
Usage
`>Import-Module -Name .\CreateTeam.ps1`
`>Create-Team -OrgName <Orgnaization Name>`
