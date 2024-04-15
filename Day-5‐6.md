# Cloud Computing Challenge Day 5-6

Virtual machines are one of the main services used by cloud providers. For Day 5-6 of the Cozy Cloud Challenge, we will be deploying an Azure Virtual Machine and going over the steps taken to complete this task.

&nbsp;

![Screenshot 2024-04-14 175541](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/8f74ac2d-6dcb-48e5-a69d-8e050a5ea069)

Firstly, we will be opening our Azure portal and this menu should appear on the home screen. Since we are launching a virtual machine, we will select the "Virtual machines" tab. Once that is done, we should see the screen shown below:

![Screenshot 2024-04-14 175623](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/89b54843-eba0-4e29-8438-a32a01acef05)

This screen will display a list of all the virtual machines the specific account had deployed and will give the current status of each virtual machine (running, stopped, etc.). From this view you will select "Create" to see this dropdown menu:  

![Screenshot 2024-04-14 175655](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/c914ac29-d3c7-4e33-9efb-db9b86808144)

From here we will select "Azure virtual machine" so that we are able to add our own intended configuration settings for the machine.

![Screenshot 2024-04-14 182705](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/68e76197-0ca1-47b5-a763-0e1fc97fb787)

I would suggest creating a new resource group for this virtual machine that can also be used for all the other resources we deploy within this challenge since these resources are being used for learning / testing purposes. After that configure the settings to place the Region to one closest to you. We will be making a Ubuntu Linux virtual machine. Copy all the other settings. 

Select the virtual machine size  and authentication size of your choice. 

![Screenshot 2024-04-14 182729](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/873834ef-8bfc-4455-9bb0-e1833d504a05)

Click next to open the Disks tab. Click the dropdown for the OS Disk type and select "Standard SSD"

![Screenshot 2024-04-14 182841](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/02da5887-75f0-40fb-bc4e-8e1b7f1b9ba2)

Once that is done click next to get to the Network tab. Leave all the settings as default. A virtual network will be automatically created for the virtual machine and it will also receive it's own subnet and IP address.

![a95ab99264db8a3e09a3cf8597d4ebe2](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/b6b896fd-e7de-4983-ac8f-880fe92a2a40)

Click next until you reach the "Review + create" tab. Leave the settings at default for the Managements, Monitoring, and Tags tab. Review all your settings and make sure everything is good to go. Finally, you can click "Create" and wait as your virtual machine is getting deployed. The deployment process should not take longer than 3 minutes.  

![Screenshot 2024-04-14 185131](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/473c6270-3f8f-4162-ac1e-c1624b9b0d63)

This is how it will look when your deployment is complete. To view your resource, click "Go to resource". Once you are there, be sure to click "Stop" so that the virtual machine is not running for the time that you are not using it to avoid unnecessary charges.

![Screenshot 2024-04-14 185225](https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/d3dc1d86-8bf3-46ad-9e72-45938470af14)

With that being complete, you have successfully deployed an Ubuntu virtual machine on Azure. Congratulations!

&nbsp;

&nbsp;

&nbsp;