# Requirements
PANACEA OneGate depends on an OpenNebula installation and has to be deployed in the server where OpenNebula is running. 
> This requirement will be removed in upcoming releases

# Installation
    $ git clone https://github.com/dsa-research/onegate-panacea.git
    $ cd onegate-panacea
    $ sudo ./install.sh -u $ONEADMIN_USER -g $ONEADMIN_GROUP

# Configuration
The OneGate configuration file can be found at /etc/one/onegate-server.conf. It uses YAML syntax to define the following options:

_Server Configuration_
* **one_xmlrpc**: OpenNebula daemon host and port
* **host**: Host where OneGate will listen
* **port**: Port where OneGate will listen

_Log_
* **debug_level**: Log debug level. 0 = ERROR, 1 = WARNING, 2 = INFO, 3 = DEBUG

_OneFlow_
* **oneflow_server**: Endpoint where the OneFlow server is listening.

````
################################################################################
# Server Configuration
################################################################################

# OpenNebula sever contact information
#
:one_xmlrpc: http://localhost:2633/RPC2

# Server Configuration
#
:host: 127.0.0.1
:port: 5030

################################################################################
# Log
################################################################################

# Log debug level
#   0 = ERROR, 1 = WARNING, 2 = INFO, 3 = DEBUG
#
:debug_level: 3

################################################################################
# OneFlow Endpoint
################################################################################

:oneflow_server: http://localhost:2474
````

# Enable OneGate in oned.conf
Before your VMs can communicate with OneGate, you need to edit `/etc/one/oned.conf` and set the OneGate endpoint. This IP must be reachable from your VMs.

    ONEGATE_ENDPOINT = "http://IP_WHERE_ONEGATE_IS_LISTENING:5030"

# Start OneGate
To start and stop the server, use the onegate-server start/stop command:

    $ onegate-server start
    onegate-server started

Inside /var/log/one/ you will find new log files for the server:

    /var/log/one/onegate.error
    /var/log/one/onegate.log