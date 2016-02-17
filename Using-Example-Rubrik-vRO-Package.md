Switch to Design mode and import the Rubrik vRO package which can be found here: https://github.com/rubrikinc/vRO-Workflow/releases

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/import-package.jpg)
 
Select “Import and trust provider”
 
![](https://github.com/rubrikinc/vRO-Workflow/blob/images/import-cert.jpg)

Select “Import selected elements” to import everything in the package

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/import-package-elements.jpg)

Now we have to set our credentials for the Rubrik cluster.  Navigate to Configurations and edit the “RubrikCredentials” configuration element

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/navigate-to-configs.jpg)
 
Set the appropriate values for userId and password and “save and close”

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/set-username-password.jpg)
 
Now that we have our credentials setup for authentication, we need to add Rubrik as a REST host in this vRO instance.  Navigate to Workflows and Run the workflow to “Add a REST host”

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-host.jpg)
 
In this example we are going to add the first node in our cluster

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-host-1a.jpg)

Set a proxy if necessary

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-host-1b.jpg)

Host authentication should be “NONE”

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-host-2a.jpg)

Verify target hostname should be set to "No"

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-host-3a.jpg)

We now have a REST host in vRO that we can start creating REST operations with.  To start, let’s run the workflow “Add a REST operation” so we can authenticate against Rubrik

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-operation.jpg)

Click “Not set” to select the Rubrik host we just added

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-operation-1a.jpg)

Select the Rubrik host 

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/select-rest-host.jpg)

Here, we are calling this operation “POST Login” since that’s what it does, but you can name it whatever you’d like.  The REST call itself is “POST /login” and the content is going to be in JSON format.

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-operation-1a-2.jpg)   
 
Now that we have our REST operation setup, we can update the reference to that REST call in the Rubrik package workflow we imported earlier.  If you look at the “Rubrik Get Authentication Token” workflow, you can see the value of the REST operation is “Not found”.  This is because REST hosts and operations are unique to this instance of vRO.  

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/update-rubrik-workflow.jpg)

So we need to edit this workflow and update the value with our newly created REST operation for “POST /login”

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/select-rest-operation.jpg)
 
Now you can save and run the workflow.  You should see “Login Successful” and a “Token” in the logs

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/run-workflow.jpg)

Now we are successfully running REST calls against Rubrik!  This workflow is used by all the example workflows since we need to authenticate before we can run other REST operations against Rubrik

At this point we can start updating all the other example workflows that we would like run.  Let’s take a look at the “Rubrik Assign VM to SLA Domain” workflow.  You can see there are 2 unknown REST operations that we need to update.  One call to get the SLA Domain ID from Rubrik and a second call to update the VM’s assigned SLA Domain

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/update-rubrik-workflow-2.jpg)

So we need to run the “Add a REST operation” workflow a couple more times to add these 2 REST operations.  Let's start with GET /slaDomain

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-operation-sladomain.jpg)

And once more for the “PATCH /vm/{id}” operation

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/add-rest-operation-patchvm.jpg)

Now we can go back and edit the “Rubrik Assign VM to SLA Domain” workflow and assign the values of the REST calls appropriately

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/update-rubrik-workflow-3.jpg)
 
If we run this workflow we can see it requires the name of the SLA Domain and a VM object.  These values would ideally be passed to the workflow from vRealize Automation or some other user facing front end system.  Here we are going to manually enter these values.  I'm selecting the VM named "DEMO-CENTOS-3" and assigning it to the SLA Domain called "Gold"
NOTE: slaDomainName is case sensitive

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/run-workflow-input-params.jpg)

I can see from the logs that the PATCH operation was successful so we've successfully updated the SLA domain that this VM is assigned to
 
![](https://github.com/rubrikinc/vRO-Workflow/blob/images/run-workflow-2.jpg)
 
 
 
 