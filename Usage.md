# Usage

After [preparing the Virtual Machines and Services](https://github.com/dsa-research/onegate-panacea/wiki/Preparing-VMs-and-Services), Virtual Machines belonging to one of these services will be able to interact with the OneGate server using a simple command line interface.

The available commands are the following:

````
    $ onegate vm show [VMID] [--json]

    $ onegate vm update [VMID] --data KEY=VALUE[\nKEY2=VALUE2]

    $ onegate vm ACTION VMID
        $ onegate resume [VMID]
        $ onegate stop [VMID]
        $ onegate suspend [VMID]
        $ onegate delete [VMID] [--hard]
        $ onegate shutdown [VMID] [--hard]
        $ onegate reboot [VMID] [--hard]
        $ onegate poweroff [VMID] [--hard]
        $ onegate resubmit [VMID]
        $ onegate resched [VMID]
        $ onegate unresched [VMID]
        $ onegate hold [VMID]
        $ onegate release [VMID]

    $ onegate service show [--json]

    $ onegate service scale --role ROLE --cardinality CARDINALITY
````

## Retrieving information of the VM

## Retrieving information of the Service

## Updating the VM Information

## Performing actions on a VM

## Change Service cardinality