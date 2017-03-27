Step 1. Download and import the Rubrik vRO package into your instance of vRO 
https://github.com/rubrikinc/vRO-Workflow/releases 

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-1.png)

Step 2. Edit the "Rubrik" Configuration item

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-2.png)

Step 3. Set the values for "username" and "password" to the credentials vRO will use to authenticate to your Rubrik cluster.  A "query_limit" of 9999 should be adequate for most environments.  You also need to configure the "api_url" to correspond with the version of the Rubrik API.  As of Rubrik 3.0 and 3.1 the API version is v1 and the "api_url" should be set to "api/v1/".  Leave the "rubrikHost" value empty for now

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-3.1.png)

Step 4. Next we will add Rubrik as a REST target in vRO.  Run the "Rubrik Add Cluster Instance" workflow that comes in the Rubrik vRO 2.0 package

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-4.png)

Step 5. Give the REST host a friendly name and enter the HTTPS URL used to connect to the rubrik cluster.  If required, setup proxy settings and submit the workflow

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-5.png)

Step 6. Now go back to the "Rubrik" configuration item and click to set the value for "rubrikHost" 

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-6.1.png)

Step 7. Select the host we added in the previous step

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-7.png)

Now you should be set to run all of the workflows provided in the Rubrik vRO 2.0 Package.  To verify it's working you can run the "Rubrik Get Authentication Token" workflow.  This workflow should successfully complete and output an authentication token to the logs.  This workflow is used by every workflow in the rest of the package since all the other REST calls require authentication before they can be executed.

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/GS-8.png)