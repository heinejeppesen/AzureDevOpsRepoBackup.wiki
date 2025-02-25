#Azure Storage Account
If you want to store the backups in Azure Storage Account, you need to setup one up. The files are uploaded as Blob objects.




Cleaning up old data can be done with Storage Account Data Management / Life-cycle policies (https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
Further more you can backup the storage account, if you want/need to keep data stored for legal reasons.
