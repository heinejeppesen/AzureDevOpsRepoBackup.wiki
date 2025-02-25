# Azure Automation Runbook
The runbook is where the solution is being run from. Automation runbooks is a very cost efficient way of running lightweight solutions, like this one.

Runbooks can be run manually, triggered by event or webhook or scheduled.

As example for this solution, it's scheduled to run every 30 days.
Its up to you, to decide how often it's relevant to run the backup.

## Prepare script
Grab a copy of the PowerShell script 'AzureDevOpsRepoBackup.ps1' in the solution and open it in your favorite editor.

In the top of the script, variables needs updating to fit your environment.

The $AzureDevOpsOrganization is the name of the organization in DevOps you wish to backup.
Its usually the last of your the url for accessing DevOps, like https://dev.azure.com/MyOrg

Replace betaplace with your

![alt text](image-8.png)


