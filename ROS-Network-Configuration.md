### TODO: This page is a work in progress - Trey

ROS allows us to network multiple machines together, all using the same `roscore`, so that nodes on different vehicles, or a host laptop can all communicate.

This wiki page references material from the ROS wiki pages for [Network Setup](http://wiki.ros.org/ROS/NetworkSetup#Name_resolution) and [Running ROS on Mulitple Machines](http://wiki.ros.org/ROS/Tutorials/MultipleMachines).

### Important Network Properties
* You only need one master. Select one machine to run it on.
* All nodes must be configured to use the same master, via ROS_MASTER_URI.
* There must be complete, bi-directional connectivity between all pairs of machines, on all ports (see ROS/NetworkSetup).
* Each machine must advertise itself by a name that all other machines can resolve (see ROS/NetworkSetup).

There are three important ROS environment variables that help to control networking behavior:
1. **ROS_MASTER_URI:** tells the nodes what address on the network the master is located
2. **ROS_HOSTNAME:**
3. **ROS_IP:** ROS_IP and ROS_HOSTNAME are optional environment variable that sets the declared network address of a ROS Node or tool. The options are mutually exclusive, if both are set ROS_HOSTNAME will take precedence. Use ROS_IP if you are specifying an IP address, and ROS_HOSTNAME if you are specifying a host name. When a ROS component reports a URI to the master or other components, this value will be used. This setting is only needed in situations where you have multiple addresses for a computer and need to force ROS to a particular one.

### Notes
* to get the hostname of a machine
`hostname`

* to check if a machine can resolve its own name, on that machine run
`ping <HOSTNAME>` where `<HOSTNAME>` is the hostname of that machine.

* to check if a machine can resolve another machine's hostname, on one machine run
`ping <OTHER_NAME>` where `<OTHER_NAME>` is the hostname of the other machine. Do this for both machines.

* to find your public IP address on the wireless network you are currently connected to
`hostname -I`

* to check the status of an environment variable on a machine run `echo`, and prepend a `$` in front of the environment variable name, ex. `echo $ROS_MASTER_URI` to return the `ROS_MASTER_URI` environment variable.

* environment variables persist only for each terminal session, not globally on your system. To get them to persist, add the proper export commands **to your .bashrc file**.

* `ROS_MASTER_URI` has a prefix and a portsuffix, ex: `export ROS_MASTER_URI=http://trey-thinkpad:11311`