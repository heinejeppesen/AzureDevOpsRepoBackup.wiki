# Setup Automation Account
This documentation will not cover the basics of setting up an Azure Automation account.

It also does not provide any explanation to System- or User Assigned Identities and the differences/advantages/disadvantages to these.

Please read Microsoft's documentation on these subjects.

The Automation account for the documentation is called 'aaDevOpsBackup'

## Identity
To connect to resources, an account is required to access them.

Azure Automation provides the ability to use either a System- or User Assigned Identity. It's up to you to decide which to use, but the documentation is for using a System Managed Identity.

Under the Identity tab, choose either System assigned or User assigned.
![alt text](image.png)

Proceeding with System assigned, click the Status to On and click Save.

![alt text](image-1.png)

Now we have an account and we can grant that account some permissions in Azure DevOps.

# Azure DevOps.
Open Azure DevOps - my test organization is called "BetaPlace", so https://dev.azure.com/BetaPlace for me in a browser.

Go to "Organization settings" in the lower left corner and choose Users.

![alt text](image-2.png)

Click Add users in the right top side.

At 'Users or Service Principals' enter the name of the Azure Automation account created earlier. In my case 'aaDevOpsBackup'. If you are using a User assiged identity, it's the name of the user identity.

Set 'Access level' to 'Stakeholder'. This is very important, as Basic does not grant the permission to export.

If you only plan on backing up a single or a few project, you can choose it here. Otherwise leave 'Add to Projects' empty for now.

Uncheck 'Send email invites' if you want - It won't send mail anyway.

Click Add.

![alt text](image-3.png)

It takes a few seconds to add the service principal.

##Azure DevOps project access.
If you previously selected only a single or a few project to grant access to, you can see/revoke this access under each Project's 'Project settings'.

The identity should be present in the "Contributors" group.
Here you can remove it, to revoke direct access or on new projects, add it to be able to backup.

Please be aware you need to maintain this access - Add for new projects.

## Azure DevOps - Access to all projects
In order to backup all projects, existing and future ones, with minimal effort, this method can be used.

Please note this does grant significant permissions to all projects, so you must restrict access to your Automation Account / User identity.
It's equivalent to granting Contributor to individual projects.

Under 'Organization settings', choose 'Permissions'.
Click 'Project Collection Administrators' and 'Members'.
Click 'Add'

At 'Users or Service Principals' enter the name of the Azure Automation account created earlier. In my case 'aaDevOpsBackup'. If you are using a User assiged identity, it's the name of the user identity.

The identity now has full access to all repositories, branches, pipelines,  and boards in DevOps.

If you know of a better way to limit scope, please let me know.

# Setup Storage Account
Create an Azure Storage Account.

I will only document the things relevant to the solution.
Securing the Storage Account is up to you.

If you connect the Storage Account using Private Endpoint, then you should probably also do the same for the Azure Automation account. Otherwise it might be difficult for the Automation account to reach the Storage Account.

Using a Premium storage account is probably overkill for this purpose, so I suggest you make it a Standard.

For the solution, the most critical part is ensuring access is granted to the account running in the solution. In case of the example, this is the System assigned identity for 'aaDevOpsBackup' Automation Account.

## Access Tier
Azure provides several tiers for storing data.
If this Storage Account is only used for DevOps backup, I suggest you choose either Cool, Cold or Archive tier.

From https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview#default-account-access-tier-setting:

- Cool tier - An online tier optimized for storing data that is infrequently accessed or modified. Data in the cool tier should be stored for a minimum of 30 days. The cool tier has lower storage costs and higher access costs compared to the hot tier.

- Cold tier - An online tier optimized for storing data that is rarely accessed or modified, but still requires fast retrieval. Data in the cold tier should be stored for a minimum of 90 days. The cold tier has lower storage costs and higher access costs compared to the cool tier.

- Archive tier - An offline tier optimized for storing data that is rarely accessed, and that has flexible latency requirements, on the order of hours. Data in the archive tier should be stored for a minimum of 180 days.

Based on the above for a dedicated Storage Account, I would probably choose Cold or maybe even Archive.

## Container / Permissions
In the Storage Account, expand the Data storage tab and select Containers.
Click + Container in the top and create a new container. This is equivalent to a folder in Blob storage.
Name it something meaningful. In my case I named it 'devopsbackup'

Click the newly created Container and go to Access Control (IAM)
Add > Add role assignment

Find 'Storage Blob Data Contributor' (simply search for Blob in the search box) and select it.

![alt text](image-6.png)

Click next and choose 'Managed identity' and select members.
Choose the Subscription where the Automation account was created in and in the 'Managed identity' drop down, choose Automation Accounts. This will limit results to objects used by Automation Accounts.

![alt text](image-7.png)

Select the aaDevOpsBackup account and click next and assign the permission.

The account now has access to contribute (read/write/delete) to the storage account.

## Optimize Storage Costs
If you really want to optimize cost and keep backups for a long time, you could upload to one account on the Cool or Cold tier and then use the Lifecycle Management feature of the storage account, to move data to an Archive tier after XX days/months.

Before going into this, please educate yourself on this topic. There are also cost involved in moving and retrieving data.

See https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview for further info

## Cleaning up Storage Account
Using Blob Lifecycle Management the storage account can automatically move or delete older files.
So if you only want to keep backups for i.e. 12 months, it's possible to have lifecycle management clean out files older than X days/months/years.

Examples of this can be found here: https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-configure


# Prepare script
Grab a copy of the PowerShell script 'AzureDevOpsRepoBackup.ps1' in the solution and open it in your favorite editor.

In the top of the script, variables needs updating to fit your environment.

The $AzureDevOpsOrganization is the name of the organization in DevOps you wish to backup.
Its usually the last of your the url for accessing DevOps, like https://dev.azure.com/MyOrg

Replace 'MyOrg' with your DevOps organization name.
Next update the $storageAccountName variable with the name of the Storage Account you are using or created earlier.
Same for $containerName variable - enter the name of the container, where the access was granted on.


![alt text](image-8.png)


If you are testing with one or two DevOps projects, use the $ProjectsInScope variable to enter them.
In the example, I'm testing with two DevOps projects called Maester and DevOpsTesting.

![alt text](image-9.png)

If you want to backup all projects, change to 'All' as commented out below.

The three other variables can be modified as you see fit.
I suggest you leave them for initial testing and only change if necessary.

![alt text](image-10.png)

Consider saving the file locally at this point.

# Setup Azure Automation Runbook
The runbook is where the solution is being run from. Automation runbooks is a very cost efficient way of running lightweight solutions, like this one.

Runbooks can be run manually, triggered by event or webhook or scheduled.

As example for this solution, it's scheduled to run every 30 days.
Its up to you, to decide how often it's relevant to run the backup.

Go into the Automation account created and expand 'Process Automation'
Click Runbooks and click the +Create button in the top.

Choose Create new (to paste script in) or Browse for file if you saved the file earlier.
Enter a name for the Runbook, like 'DevOpsBackup' and choose 'PowerShell' as Runbook type.

For Runtime environment, select from existing choose latest PowerShell version. In my case, it's 7.2.

![alt text](image-11.png)

Click next and enter tags as your environment requires and click Review + Create and create the runbook.

After the runbook is created, the script is shown in the builtin editor.
Verify your variables is correct and click Save in the top corner, followed by Publish.

If you want to run a simple test, don't Publish but click Test instead.
This opens the Test pane and you can click Start here. This can help debugging any issues.

## Adding schedule to Runbook
Once the runbook is saved and published, it should be scheduled to run.
As example we schedule it to run every 30 days, but it's up to you how often you want it to run.

Go to Resources -> Schedules under the runbook.
Click +Add schedule in the top and choose 'Link a schedule to your runbook'.

Click +Add schedule in the top again. In the right side, a new small dialog should appear.

Name: Every 30 days
Starts: Choose start date and time - Set time at evening/night (for majority of developers) to have minimal changes occur while it runs - Not important, just a good idea.
Time zone: Set to what ever fits your needs and start time.
Recurrence: Recurring
Recur every: 30 days
Expiration : No

Click Create and click OK.

![alt text](image-12.png)


Results under Schedules for the example should be:

![SetupSchedule](image-13.png)

You can have multiple schedules if necessary. Refer to Azure Automation Runbook documentation for further details.

## Running / Testing backup now.
Go to the Runbook overview in and click Start.

![alt text](image-14.png)

This will start the runbook now, outside any schedule.
Once Status changes to Completed, the backup should have occurred.

Please note it takes a few minutes to start, execute and finish the runbook.

Go to the Storage Account container and use the 'Storage Browser' to look inside the Blob Containers.
![BackupResult](image-16.png)

### Logging / Script output
Output including caught errors can be found under 'All Logs' when looking at the job.

![Logging](image-15.png)

Notice the script connected and found zero repositories, with zero branches?
No errors, just nothing found. So either the repositories exists and has no branches or something is wrong.

Typically indicates missing permissions in the projects. Ensure managed identity has either Contributor access on the individual projects or Project Collection Administrator, as documented in the DevOps permission setup.