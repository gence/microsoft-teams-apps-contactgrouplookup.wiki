
The app uses the following data stores:

1. Azure Storage Account

   - [Table] Stores details of favorite contact groups.
   - [Table] Stores details of favorite contact group members.
   - [Table] Stores details of user page size choices.

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

### Storage account

**FavoriteDistributionLists** 

The **FavoriteDistributionLists** table stores data about contact groups added to favorites by the user. Each row in table has following columns: 

|Attribute|Comment|
|---|---|
|PartitionKey|Represents Azure Active Directory Id of user.|
|RowKey|Represents contact group GUID.|
|PinStatus|Represents pinned status as true or false.|

**FavoriteDistributionListMembers**

The **FavoriteDistributionListMembers** table stores data about contacts of the favorite contact groups. Each row in the table has following columns:  

|Attribute|Comment|
|---|---|
|PartitionKey|Represents Azure Active Directory Id of user.|
|RowKey|Represents contact group member GUID.|
|DistributionListID|Represents contact group GUID.|

**UserPageSizeChoices**

The **UserPageSizeChoices** table is used to maintain page size chosen for contact group page or contact group member page. Each row in the table has the following columns:  

|Attribute|Comment|
|---|---|
|PartitionKey|‘default’ as constant value.|
|RowKey|Represents Azure Active Directory Id of user.|
|DistributionListMemberPageSize|Contact group members screen page size.|
|DistributionListPageSize|Contact group main screen page size|