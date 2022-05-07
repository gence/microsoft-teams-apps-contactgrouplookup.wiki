
## Assumptions


The estimate below assumes:

-   500 users in the tenant
-   Each user performs 10 add, delete, pin or unpin operations per day.


  

## [](/wiki/costestimate#sku-recommendations)SKU recommendations

The recommended SKUs for a production environment are:

-   App Service: Standard (S2)
  

## [](/wiki/costestimate#estimated-load)Estimated load

**Data storage**: 1 GB max

**Table data operations**:
-   Storage is used to store favorite contact groups, favorite contact group members and user page size choices.
-   Total number of read calls to storage =  500 users in tenant * 10 read calls per day * 31 days in a month  = 1,55,000 read activities/month.
- Total number of write calls to storage =  500 users in tenant * 5 write calls per day * 31 days in a month  = 77,500 write activities/month.
- Total storage read/write calls = 2,32,500.
  
## [](/wiki/costestimate#estimated-cost)Estimated cost

  
**IMPORTANT:** This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 16 June 2020, for the West US 2 region.

Use the [Azure Pricing Calculator](https://azure.com/e/a3772f15db6f4b70a8d9254e13340381) to model different service tiers and usage patterns.

| Resource | Tier | Load | Price|
|---|---|---|---|
|Storage account (Table)|Standard_LRS|< 1GB data, 232500 operations|$0.045 + $0.0005 = $0.05|
|App Service Plan|S2|744 hours|$148.70|
|App Service (Tab)|-||(charged to App Service Plan)|
|Application Insights|-|< 5GB data|(free up to 5 GB)|
|Front Door|-|1 rule, 744 hours|$22.54|
|**Total**|||**$171.39**|