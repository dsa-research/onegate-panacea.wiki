After [preparing the Virtual Machines and Services](https://github.com/dsa-research/onegate-panacea/wiki/Preparing-VMs-and-Services), Virtual Machines belonging to one of these services will be able to interact with the OneGate server using a simple command line interface.

Available commands and usage are shown with `onegate -h`:

````
$ onegate -h
Available commands
    $ onegate vm show [VMID] [--json]

    $ onegate vm update [VMID] --data KEY=VALUE[\nKEY2=VALUE2]

    $ onegate vm ACTION VMID
        $ onegate vm resume [VMID]
        $ onegate vm stop [VMID]
        $ onegate vm suspend [VMID]
        $ onegate vm delete [VMID] [--hard]
        $ onegate vm shutdown [VMID] [--hard]
        $ onegate vm reboot [VMID] [--hard]
        $ onegate vm poweroff [VMID] [--hard]
        $ onegate vm resubmit [VMID]
        $ onegate vm resched [VMID]
        $ onegate vm unresched [VMID]
        $ onegate vm hold [VMID]
        $ onegate vm release [VMID]

    $ onegate service show [--json]

    $ onegate service scale --role ROLE --cardinality CARDINALITY
````

With the appropriate policies implemented in the service, these mechanisms allow services to be self-managed, enabling self-configuration, self-healing, self-optimization and self-protection.

## Self-Awareness

There are several actions available to retrieve information of the Virtual Machine and the Service it belongs to. A Virtual Machine can also retrieve information of other Virtual Machines that are part of the Service.

### Retrieving information of the VM

Using the `onegate vm show` command the information of the Virtual Machine will be retrieved. For a detailed version use the `--json` option and all the information will be returned in JSON format.

If no argument is provided, the information of the current Virtual Machine will be retrieved. Alternatively, a VM ID can be provided to retrieve the information of a specific Virtual Machine.

````
$ onegate vm show
VM 8
NAME                : master_0_(service_1)
STATE               : RUNNING
IP                  : 192.168.122.23
````

### Retrieving information of the Service

Using the `onegate service show` command the information of the Service will be retrieved. For a detailed version use the `--json` option and all the information will be returned in JSON format.

````
$ onegate service show
SERVICE 1
NAME                : PANACEA service
STATE               : RUNNING

ROLE master
VM 8
NAME                : master_0_(service_1)
STATE               : RUNNING
IP                  : 192.168.122.23

ROLE slave
VM 9
NAME                : slave_0_(service_1)
STATE               : RUNNING
````

### Updating the VM Information

The Virtual Machine can update the information of itself or other Virtual Machine of the Service. This information can be retrieved from any of the Virtual Machines. 

For example, the master Virtual Machine can change the `ACTIVE` attribute from one Virtual Machine to another one. Then, this information can be used to trigger any kind of action in the other Virtual Machine.

````
$ onegate vm update 9 --data ACTIVE=YES
$ onegate vm show 9 --json
{
  "VM": {
    "NAME": "slave_0_(service_1)",
    "ID": "9",
    "STATE": "3",
    "LCM_STATE": "3",
    "USER_TEMPLATE": {
      "ACTIVE": "YES",
      "FROM_APP": "4fc76a938fb81d3517000003",
      "FROM_APP_NAME": "ttylinux - kvm",
      "LOGO": "images/logos/linux.png",
      "ROLE_NAME": "slave",
      "SERVICE_ID": "1"
    },
    "TEMPLATE": {
      "NIC": [

      ]
    }
  }
}
````

## Self-Configuration

There are several actions to adapt the Service to a given situation. Actions on any of the Virtual Machines can be performed individually. Also, the size of the service can be customized just specifying a cardinality for each of the roles.

### Performing actions on a VM

One of the following actions can be performed in any of the Virtual Machines of the Service. Again, if no VM ID is provided as argument, the action will be performed on the current Virtual Machine.

* `onegate vm resume`: Resumes the execution of the a saved VM.
 
    Valid states: STOPPED, SUSPENDED, UNDEPLOYED, POWEROFF
* `onegate vm stop`: Stops a running VM. The VM state is saved and transferred back to the front-end along with the disk files. 

    Valid states: RUNNING
* `onegate vm suspend`:  Saves a running VM. It is the same as `onegate vm stop`, but the files are left in the remote machine to later restart the VM there (i.e. the resources are not freed and there is no need to re-schedule the VM).

    Valid states: RUNNING
* `onegate vm delete`: Deletes the given VM. Using --recreate resubmits the VM. With --hard it unplugs the VM.

    Valid states: ANY
* `onegate vm shutdown`: Shuts down the given VM. The VM life cycle will end. With --hard it unplugs the VM.

    Valid states: RUNNING, UNKNOWN (with --hard)
* `onegate vm reboot`: Reboots the given VM, this is equivalent to execute the reboot command from the VM console. The VM will be ungracefully rebooted if --hard is used.

    Valid states: RUNNING
* `onegate vm poweroff`: Powers off the given VM. The VM will remain in the poweroff state, and can be powered on with the `onegate vm resume` command.

    Valid states: RUNNING
* `onegate vm resubmit`: Resubmits the VM to PENDING state to re-deploy a fresh copy of the same VM.

    Valid states: ANY
* `onegate vm resched`: Sets the rescheduling flag for the VM. The VM will be moved to a different host based on the scheduling policies.

    Valid states: RUNNING
* `onegate vm unresched`:  Unsets the rescheduling flag for the VM.

    Valid states: RUNNING
* `onegate vm hold`: Sets the given VM on hold. A VM on hold is not scheduled until it is released.

    Valid states: PENDING
* `onegate vm release`: Releases a VM on hold. See `onegate vm hold`

    Valid states: HOLD

````
$ onegate vm shutdown --hard 9
````

### Change Service cardinality

The number of Virtual Machines of a Service can be also modified from any of the Virtual Machines that have access to the OneGate Server. The Virtual Machines of Services are grouped in roles and each role has a cardinality (number of Virtual Machines). This cardinality can be increased or decreased, in case the given cardinality is lower than the current one, Virtual Machines will be shut down to meet the given number. If the cardinality is greater than the current one, new Virtual Machines will be instantiated using the template associated to the role.

````
$ onegate service scale --role slave --cardinality 2
$ onegate service show
SERVICE 1
NAME                : PANACEA service
STATE               : SCALING

ROLE master
VM 8
NAME                : master_0_(service_1)
STATE               : RUNNING
IP                  : 192.168.122.23

ROLE slave
VM 9
NAME                : slave_0_(service_1)
STATE               : RUNNING
VM 10
NAME                : slave_1_(service_1)
STATE               : PENDING
````