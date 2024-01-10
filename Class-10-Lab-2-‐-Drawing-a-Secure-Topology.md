# Task

Go to the [diagrams.net](https://diagrams.net) website and create a drawing of a topology consisting of the following components:

1. Two firewalls (DMZ)
2. Three routers
3. Two switches
4. 20 workstations in four departments
5. Public web application server
6. Mail relay server
7. WAF – Web Application Firewall protects your web apps by enforcing a policy to filter, monitor, and block any HTTPS traffic to and from the web application.
8. SIEM server
9. Web server database
10. Honeypot
11. DLP

# Answer

A router is placed at the intersection of each network to route packets to their destination.

A firewall is placed immediately after the router to inspect packets and filter incoming and outgoing traffic.

Since we cannot connect all workstations and servers directly to the router because of security reasons and since most routers do not have enough physical ports for the machine, we use switches to accomplish this task.

The workstations are placed in the LAN network behind all the security mechanisms, since they are meant to be part of the internal network.

The web application server is placed in the DMZ, since it needs to be accessed from the outside. A WAF is placed before it for added protection.

The mail relay is also placed in the DMZ since it also requires access from the outside.

The SIEM server will be the LAN network, segmented into separate subnets to be used by servers.

Honeypots are placed in strategic locations in the environment to create traps in places that hackers will often try to access.


![Secure Topology](https://github.com/Justin-Boyd/CIT-Class/blob/main/images/Secure%20Topology.png)