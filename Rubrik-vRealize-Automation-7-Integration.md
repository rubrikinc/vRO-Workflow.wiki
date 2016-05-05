# Create Rubrik SLA Property Definition

Under Administration create a new definition called “Vm.RubrikSLADomain”

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-1.png)

I chose to make this a required field when requesting a new VM since we require some degree of backup/recovery for all our systems.  

Next setup the dropdown list that will contain values for all the SLA Domains you’ve defined in the Rubrik platform.  For the purposes of this example, I will stick with the out-of-the-box values of Gold, Silver, and Bronze.  

_NOTE: The property definition name and the predefined values are all case sensitive_

# Create a Property Group

Now create a new property group and give it a name.  We need to add the “Vm.RubrikSLADomain” property we just created to this new property group.  In addition to that, we need to add a built-in property called “Extensibility.Lifecycle.Properties.VMPSMasterWorkflow32.MachineProvisioned” with a value of “__*,*” (double underscore, asterisk, comma, asterisk)

The second property name defines the state in which to pass the properties of the virtual machine to vRealize Orchestrator.  In this case “MachineProvisioned” is the last part of the property name because we will be running the Orchestrator workflow once the machine has been provisioned.  The value is a wildcard that will pass all the hidden properties of the provisioned VM to the Orchestrator workflow.  These values are required by Orchestrator and Rubrik to complete the SLA Domain assignment for the new VM.

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-2.png)

# Add Property Group to Blueprint(s)

Now you can head over to the Design tab and add this new property group to your blueprints.  This will add the custom dropdown to the catalog request form for each blueprint it’s assigned to.

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-3.png)

# Create Workflow Subscription

At this point we have vRA setup to allow requestors to select the Rubrik SLA Domain and to pass that value and other required VM properties during the provisioning process.  Now we need to create event subscription to define when to initiate the workflow and which workflow to use.

Go to back to Administration and select Events->Subscriptions.  Create a new subscription and select “Machine provisioning” as the event topic

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-4.png)

Here we need to set the subscription to “run based on conditions” and “all of the following”.  Add all 3 expressions seen here:

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-5.png)

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-6.png)

Now select the vRO workflow for assigning the VM to a Rubrik SLA Domain

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-7.png)

That’s it, just make sure you publish the new Subscription and you can now request a backup policy in Rubrik through the vRA request catalog!  No more need to use those pesky backup forms!  Keep reading if you’re interested in how the workflow is actually working behind the scenes

# Examining the vRO Workflow

Looking at the workflow there are 5 steps involved in the process

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-8.png)

### Step 1: Get Properties from vRA

Remember the custom property and that MachineProvisioned property that we configured in vRA.  This scriptable task is grabbing those from vRA and assigning them to vRO variables.  Specifically, the VM name and unique ID, as well as the Rubrik SLA Domain that was selected by the requestor.  Remember we gave it the case sensitive name “Vm.RubrikSLADomain”, you can see below that we use that name to pull the value into the vRO workflow here:

![](https://github.com/rubrikinc/vRO-Workflow/blob/images/VRA-9.png)

### Step 2: Get VM by Name and UID

Next we need to get the VM object using the VM Name and UID from the previous step.  This is a built-in vRO workflow

### Step 3: Get vCenter Name from VM

Once we have the VM object we can use that to figure out what vCenter it lives in.  We need to know the vCenter so we can tell Rubrik to refresh its’ vCenter inventory to pick up the newly created VM.  Otherwise Rubrik may not know about the new VM by the time we attempt to assign an SLA domain to it

### Step 4: Rubrik vCenter Refresh

Now we can call the Rubrik vRO workflow to refresh the vCenter inventory

### Step 5: Rubrik Assign VM to SLA Domain

Finally, we execute the appropriate REST calls to actually assign this new VM to an SLA domain in the Rubrik platform 
