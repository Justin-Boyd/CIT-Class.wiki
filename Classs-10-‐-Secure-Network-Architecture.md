# Security Considerations

## Network Architecture Considerations

* Different topologies suit different needs.
* Planned prior to the deployment of hardware.
* Network architecture must be secured to compensate for the lack of TCP/IP safety.

## Network & Host Device Review

* Most devices that connect to a network are hosts.
* Host devices include computers, IoT and more.
* Node include hosts and intermediary devices.
* The devices must have an IP address.

## TCP/IP Security

* TCP/IP was not designed with security in mind.
* TCP/IP flaws fall into two categories:
  *  Implementation flaws
  * Protocol flaws
* Both were addressed via new technology.

# Concepts & Technologies

## People, Processes, Technologies

* Security involves a balance among people, processes, and technologies.
* When appropriate processes are defined, people will be more effective in their tasks and technology will help them accomplish their tasks.

## Key Security Points

* Low Hanging Fruit
  * Easy targets for a hacker to pursue like unpatched or outdated software or firmware.

* Securing the Weakest Link
  * Training employees for cyber awareness.

* The Least Privilege Model
  * Limit the damage that can result from an accident of free access permission.

## Patch management

* A patch is a piece of code designed to improve an existing program.
* When a bug is discovered in a program, the vendor creates a patch to correct the issue.
* Proper patch management can prevent newly found vulnerabilities from being exploited.

# Secure Architecture Technologies

## Network Segmentation

* Divide a network into multiple segments or subnets.
* Prevent an attacker's lateral movement.
* Employ zero-trust and use-trust assumptions.

## Demilitarized Zone

* DMZ, also known as a perimeter network, is a physical or logical subnet.
* Placed between a LAN and a WAN.
* Designed to provide an additional layer of security.

## Network Access Control

* A method of controlling who has access to a network.
* Access is based on rules.
* Rules are enforced by policies.

## Air-Gap Environment

* Trusted networks should be physically isolated from unsecure networks.
* Prevent incoming and outgoing traffic from the internet.
  * Malware cannot connect to C&C.
  * Malware cannot be downloaded directly via the internet.

# Disaster Recovery

## Disaster and DR

* Disaster
  * Damage caused to an organization's IT infrastructure.

* Disaster Recovery
  * An organization’s ability to recover and restore its IT infrastructure with the least impact on its business.

## Data Backup

* Data backup is the act of storing a copy of data in a separate storage location.
* A hot backup is taken from an up and running database.
* A cold backup is used when the database is offline.

## RAID

* A method in which several hard disks are combined into a single logical unit.
* RAID helps protect data by distributing it across multiple drives. 

## RAID Types

* There are multiple levels of RAID.
* Each level describes an array of disks and how the data is stored across them.

## Fault Tolerance

* An operation is sustained even if one or more components fail.
* To achieve fault tolerance, the remaining components must be able to run the system.
* Disaster recovery is based on fault tolerance. 
* An airplane with multiple engines is fault tolerant to partial engine failure.

## Failsafe Implementation

* Periodic backups are not enough.
* Neither are redundancies or fault tolerance.
* A failsafe implementation means that all components work together to prevent or minimize damage in case of a disaster.

## Risk Assessment

* A document detailing potential risks and disasters.
* Both natural and man-made disasters.
* Should be considered when building a DR plan.

# Network Attacks & Mitigation

## Network Attack Types

* Active
  * An attacker attempts to change or steal data. 
  * Typically comes after the reconnaissance phase.

* Passive
  * A system is monitored and scanned for open ports and vulnerabilities.

## Reconnaissance

* The phase in which information is collected to help decide which attack vector will be used.
* The chance of a successful attack can be determined by the quality of the reconnaissance.

## Passive Attacks & Mitigation

* Sniffing
  * Capturing data in transit between two points.
  * Network-wide encryption will mitigate this type of attack. Sniffed data is indecipherable.

* Phishing
  * A seemingly legitimate email requests sensitive information.
  * Email security and employee awareness training can mitigate this type of attack.

## Active Attacks & Mitigation

* DDoS
  * Large volumes of data sent from multiple sources to a single recipient.
  * Backup and redundancies can minimize downtime in the event of a DDoS attack.

* Information theft and data breaches
  * Network segmentation and use of the least privilege model can minimize the damage. 

# The Complete Picture

## Layered Security

* Any single security measure may be flawed or insufficient.
* Layered security measures complement each other and together cover all the bases.
* This is not the same as Defense in Depth (DiD), which includes a broader strategic scope.

## Physical Security Vs. Cybersecurity

* Physical security is more intuitive than cybersecurity.
* Online protection is useless if anyone can easily access an office and the computers in it.
* Physical security should bridge the gaps in network security.

## Summary

* There are standards, guidelines, and best practices for how to design a secure network architecture.
* The best defense is a layered approach that can bridge the gaps left by other security measures.
* A combination of physical security and network security will produce the most comprehensive framework.