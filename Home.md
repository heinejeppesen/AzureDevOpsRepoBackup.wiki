## PowerShell info

The script is tested to work with PowerShell 5.1 and 7+, but support depends on what the Azure module (Az.Storage) supports.
Its highly recommended to use PowerShell 7.x or higher. Remove the #Requires -Version 7.0 in the first line, if you want to use PowerShell 5.1.

The module used (Az.Storage) are present on Azure Automation hosts, but must be installed manually (using Install-Module) if running on private host.

Script is currently tested with:

| Module Name | Module Version |
|-------------|----------------|
| Az.Storage | 8.0.0 |

## How does it work?

For the script to access Azure DevOps, it uses the REST API provided by DevOps.

The script gets all projects and goes through those projects to find any repositories and branches in each.

For each found repository and branch, Azure DevOps is requested to generate a ZIP file and this file is saved locally, where the script runs.
Once the all repositories and branches have been exported, the script will connect to Azure and upload the files to a storage account, for safekeeping.

Cleaning up old data can be done with Storage Account Data Management / Life-cycle policies (https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
Further more you can backup the storage account, if you want/need to keep data stored for legal reasons.

The solution is built to use integrated login into DevOps and storage account.
If you run it locally, with your account - you must have access to the repository to backup and the storage account to write to.

Running as a Runbook in Azure Automation, using either System Assigned or User Assigned Managed Identity is also possible.
The identity just needs to be added into Azure DevOps and granted access to the repository, as a normal user.


## Disclaimer

Use at your own risk. ANd by risk, I mean you are responsible for veriying backups run, get uploaded and files are not corrupt.

Its highly recommended to verify that:

  1) ZIP files are not corrupt
  2) They contain the expected files and folders.
  3) The ZIP files can be retrieved and extracted.

As with any backup solution, you should really verify and test backup AND restore.
It's fairly simple. Synchronize a few of the repositories down compare (extracted size, number of files) with backup.

For a few of the repositories and branches, it can be recommended to synchronize them to a local host.
Then extract the backup of of the same repository/branch
