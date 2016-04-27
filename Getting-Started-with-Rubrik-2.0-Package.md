1. Download and import the Rubrik vRO package into your instance of vRO



2. Edit the "Rubrik" Configuration item



3. Set the values for "userId" and "Password" to the credentials vRO will use to authenticate to your Rubrik cluster



4. Next we will add Rubrik as a REST target in vRO.  Run the "Rubrik Add Cluster Instance" workflow that comes in the Rubrik vRO 2.0 package



5. Give the REST host a friendly name and enter the HTTPS URL used to connect to the rubrik cluster.  If required, setup proxy settings and submit the workflow



6. Now go back to the "Rubrik" configuration item and click to set the value for "rubrikHost" 



7. Select the host we added in the previous step



Now you should be setup to run all of the workflows provided in the Rubrik vRO 2.0 Package.  To verify it's working you can run the "Rubrik Get Authentication Token" workflow.  This workflow should successfully complete and output an authentication token to the logs.  This workflow is used by every workflow in the rest of the package since all the other REST calls require authentication before they can be executed.