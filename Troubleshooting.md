
# Common app template issues

Certain issues can arise that are common to many of the app templates. Please check [here](https://github.com/OfficeDev/microsoft-teams-stickers-app/wiki/Troubleshooting) for reference to these.

**Problems deploying to azure**

**1. Forgetting the appId or appDomain**

If you forgot your **appId** and **appDomain** values from the end of the deployment. You can find them in the "Configuration" section of your Web App.

-   **appId:** This is the Microsoft Application ID for the Contact Group Lookup app. It can be found in the "MicrosoftAppId" field of your configuration e.g. 5630f8a2-c2a0-4cda-bdfa-c2fa87654321. For the following steps, it will be referred to as %appId%.
-   **appDomain:** This is the base domain for the Contact Group Lookup app. It is the value in the "AzureAd:ApplicationIdURI" field of your configuration without the "api://" e.g. appName-abcdefghijklmnop.azurefd.net. For the following steps, it will be referred to as %appDomain%.



**2. Error while deploying the ARM Template**
#### Description

This happens when the resources are already created or due to some conflicts.

Errors: The resource operation completed with terminal provisioning state 'Failed'

#### Fix

In case of such a scenario, you need to navigate to the deployment center section of failed/conflict resources through the Azure portal and check the error logs to get the actual errors and fix them accordingly.

Redeploy it after fixing the issue/conflict.

**Didn't find your problem here?**

Please, report the issue [here](https://github.com/gence/microsoft-teams-app-contactgrouplookup/issues/new)