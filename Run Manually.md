# Run script manually
In order to run the script manually, like from a Terminal or from VSCode, use the following method.

You still need to setup access in DevOps and Storage account, the same way as documented in the automated way.

Get the script and make necessarry changes to it.

Find the following lines - Search for Connect-AzAccount:
![alt text](image-4.png)

Remove the -Identity parameter:
![alt text](image-5.png)

Save and run the script.

Please remember to grant the account executing the script, access to both repositories and storage account.
