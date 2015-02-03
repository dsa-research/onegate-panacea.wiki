# Prepare a Template

## Import an existing image from the Marketplace

## Prepare a custom image

# Import OneGate Files

In this repository two files are included in the share folder. The onegate script contains the command line interface to easily interact with the OneGate server and the init.sh script initializes the environment variables that will be used by the onegate command.

These files have to be imported into OpenNebula using the files tab of the Sunstone interface or running the following commands from the cli.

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

## Add OneGate files to the VM Context

After that, we have to include these files in the VM Template, this can be achieved by updating the template and clicking in the Context tab. Therefore, these files will be included in the CDROM context of the Virtual Machine and will be available inside the Virtual Machine.

## Enable OneGate in the Template

The OneGate token option in the Context tab of the template has to be enabled, so that the required information  to interact with the OneGate server (auth token and endpoint) will be injected in the CDROM context
