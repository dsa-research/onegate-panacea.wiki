# Prepare a Template

## 1. [Option A] Import an existing image from the Marketplace

The easiest way to run your first Virtual Machine is importing one of the available pristine images in the Marketplace:

* [Ubuntu 14.04](https://marketplace.c12g.com/appliance/53e7c1b28fb81d6a69000003)
* [CentOS 6.5](https://marketplace.c12g.com/appliance/53e767ba8fb81d6a69000001)
* [CentOS 7](https://marketplace.c12g.com/appliance/53e7bf928fb81d6a69000002)
* [Debian 7](https://marketplace.c12g.com/appliance/53e7c2e38fb81d6a69000004)

These images have already been contextualized and a template referencing the image will be automatically generated in OpenNebula. You can import these images from the Marketplace tab of the Sunstone interface.

![](https://github.com/dsa-research/onegate-panacea/blob/master/docs/images/marketplace_ubuntu.png)

### Define a Network Interface

After importing one of the previous images you will have to define a network interface, otherwise you will not be able to interact with the VM.

### SSH Keys

To access the Virtual Machine, as root, first add an SSH public key to it. You can add a different SSH key for each user in the Users tab of the Sunstone interface. When a user instantiates the template, her key will be automatically injected in the Virtual Machine.

![](https://github.com/dsa-research/onegate-panacea/blob/master/docs/images/admin_ssh.png)

The user will be also able to provide a SSH key from her Sunstone view:

![](https://github.com/dsa-research/onegate-panacea/blob/master/docs/images/cloud_ssh.png)

This guide will show you how to modify this image, installing packages and changing the configuration, and then saving it to a new template so other users can use it:

[Preparing resources for other users](http://docs.opennebula.org/4.10/administration/sunstone_gui/vdc_admin_view.html#prepare-resources-for-other-users)

## 1. [Option B] Prepare a custom image

There are two  basic methods to bootstrap the contents of your cloud from scratch, namely:

* **External Images**. If you already have disk images in any supported format (raw, qcow2, vmdk...) you can just add them to a datastore. Alternatively you can use any virtualization tool (e.g. virt-manager) to install an image and then add it to a OpenNebula datastore.
* **Install within OpenNebula**. You can also use OpenNebula to prepare the images for your cloud. The process will be as follows:
    * Add the installation medium to a OpenNebula datastore. Usually it will be a OS installation CD-ROM/DVD.
    * Create a DATABLOCK image of the desired capacity to install the OS. Once created change its type to OS and make it persistent.
    * Create a new template using the previous two images. Make sure to set the OS/BOOT parameter to CDROM and enable the VNC console.
    * Instantiate the template and install the OS and any additional software
    * Once you are done, shutdown the VM

> Remember to [install the context package](http://docs.opennebula.org/4.10/user/virtual_machine_setup/bcont.html#preparing-the-virtual-machine-image) in the image otherwise contextualization will not work

Once the images are ready, just create VM templates referencing the previous image with the relevant configuration attributes, including default capacity, networking or any other preset needed by your infrastructure.

## 2. Import OneGate Files

In this repository two files are included in the `share` folder. The `onegate` script contains the command line interface to easily interact with the OneGate server, while the `init.sh` script initializes the environment variables that will be used by the `onegate` command.

These files have to be imported into OpenNebula using the Files tab of the Sunstone interface or running the following commands from the CLI:

> This files will be included for the root user of the Virtual Machine, if the onegate command is going to be used as another user, you may want to modify the init.sh script before importing. 

> The init.sh script has been tested with Ubuntu 14.04

````
$ oneimage create --type CONTEXT --path $ONEGATE_REPO/share/onegate/onegate --name onegate -d files
$ oneimage create --type CONTEXT --path $ONEGATE_REPO/share/onegate/init.sh --name init.sh -d files

$ oneimage chmod onegate 644
$ oneimage chmod init.sh 644

$ oneimage list
  ID USER       GROUP      NAME            DATASTORE     SIZE TYPE PER STAT RVMS
   0 oneadmin   oneadmin   ttylinux        default        40M OS    No used    2
   3 oneadmin   oneadmin   Ubuntu-14.04    default        10G OS    No used    2
   8 oneadmin   oneadmin   Ubuntu 14.04 +  default        10G OS    No used    1
  11 oneadmin   oneadmin   init.sh         files           1M CX    No rdy     0
  12 oneadmin   oneadmin   onegate         files           1M CX    No rdy     0
````


## 3. Add OneGate files to the VM Context

After that, we have to include these files in the VM Template, this can be achieved by updating the template and clicking in the Context tab. Therefore, these files will be included in the CDROM context of the Virtual Machine and will be available inside the Virtual Machine.

![](https://github.com/dsa-research/onegate-panacea/blob/master/docs/images/files_context.png)

## 4. Enable OneGate in the Template

The OneGate token option in the Context tab of the template has to be enabled, so that the required information  to interact with the OneGate server (auth token and endpoint) will be injected in the CDROM context.

![](https://github.com/dsa-research/onegate-panacea/blob/master/docs/images/onegate_context.png)

## 5. Check permissions

If this template is going to be used by other users than oneadmin you will have to change the image and template permissions to allow "others" to use both resources. 

# Prepare a Service Template

OneFlow allows users and administrators to define, execute and manage multi-tiered applications, or services composed of interconnected Virtual Machines with deployment dependencies between them. Each group of Virtual Machines is deployed and managed as a single entity, and is completely integrated with the advanced OpenNebula user and group management.

Benefits:
* Define multi-tiered applications (services) as collection of applications
* Manage multi-tiered applications as a single entity
* Automatic execution of services with dependencies
* Provide configurable services from a catalog and self-service portal
* Enable tight, efficient administrative control
* Fine-grained access control for the secure sharing of services with other users
* Auto-scaling policies based on performance metrics and schedule

For more information on how to prepare a Service Template and how the OneFlow component works, please check the following guides:

* [OneFlow Server Configuration](http://docs.opennebula.org/4.10/advanced_administration/application_flow_and_auto-scaling/appflow_configure.html#appflow-configure)
* [Managing Multi-Tier Applications](http://docs.opennebula.org/4.10/advanced_administration/application_flow_and_auto-scaling/appflow_use_cli.html#appflow-use-cli)