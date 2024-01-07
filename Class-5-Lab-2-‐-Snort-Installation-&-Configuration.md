# Task 1: Configure pfSense

## Step 1

* Start the pfSense machine.

## Step 2

* Select your Windows 10 machine and click Settings.

## Step 3

* Navigate to Network, attach the adapter to Internal Network, select the network VulnCorp Network, and in the advanced settings set Allow VMs in promiscuous mode. Click OK and start the machine.

## Step 4

* Search for the CMD in the search bar.

## Step 5

* Use the command ipconfig to check the machine's IP address. Verify that it accepted the network configuration from pfSense.
* Note: If the machine still didn’t get an IP address, perform step 6 of the last task of the previous lab.

## Step 6

* Use the command ping 8.8.8.8 to verify internet connection.

## Step 7

* Open the browser and type the LAN IP address of pfSense, 10.0.0.1, in the URL field.

## Step 8

* Click Advanced and then click Proceed.

## Step 9

* Use username admin and password pfsense to log in.

## Step 10

* When the message "Welcome to pfSense" appears, click Next.

## Step 11

* Click Next in the Netgate Support window.

## Step 12

* In the General Information page, configure the primary DNS server to 8.8.8.8 and click Next.

## Step 13

* Click Next in the Time Server Information window.

## Step 14

* Click Next in the WAN Interface Configuration window.

## Step 15

* Click Next in the LAN Interface Configuration window.

## Step 16

* Set the password Aa123456! for the admin and click Next.

## Step 17

* Click Reload to apply the changes.

## Step 18

* When the configuration success message appears, click Finish.

## Step 19

* Click Accept in the the copyright message, and close the window after it.

# Task 2: Install Snort

## Step 1

* Click System in the menu, and select Package Manager.

## Step 2

* Navigate to Available Packages.
* If there is an error or Snort cannot be found run the folling commands

```
pkg-static clean -ay
pkg-static install -fy pkg pfSense-repo pfSense-upgrade
```

## Step 3

* Search for the snort package and click Install.

## Step 4

* Confirm the installation.

## Step 5

* Continue to the next task only when an installation success message appears.

# Task 3: Snort Configuration

## Step 1

* Browse to [https://www.snort.org/users/sign_up](https://www.snort.org/users/sign_up) in a new tab, fill in the required information, and click Sign up.

## Step 2

* Open your mailbox, and open the email you received from snort. Then click Confirm my account.

## Step 3

* Sign it to your snort account.

## Step 4

* Click your user account name to open its settings.

## Step 5

* Navigate to the OinkCode and copy the code. The Oinkcode is used to download the Snort subscriber rule set.

## Step 6

* Return to the pfSense tab, click Services, and select Snort.

## Step 7

* Click Add to add a snort interface.

## Step 8

* In the General Settings, enable the interface and set it to LAN (em1).

## Step 9

* In Alert Settings, select Send Alerts to System Log. Then scroll down and click Save.

## Step 10

* Navigate to Global Settings, select Enable Snort VRT, and paste the OinkCode you copied earlier.

## Step 11

* Select Enable Snort GPLv2 and Enable ET Open. Then scroll down and click Save.

## Step 12

* Navigate to Updates and click Update Rules. A window will appear and close automatically when the update is done.

## Step 13

* After the update, the result status should be success

## Step 14

* Navigate to Snort Interfaces and click the pencil icon to edit it.

## Step 15

* Navigate to LAN Categories.

## Step 16

* Scroll down to the ruleset selection and select the following rules:
  * emerging-exploit.rules
  * emerging-icmp.rules
  * emerging-malware.rules
* Scroll down and click Save.

## Step 17

* Navigate back to Snort Interfaces and click the Start icon to monitor traffic.

## Step 18

* Enter the edit mode of the interface again.

## Step 19

* Navigate to LAN Rules and select the category custom.rules.

## Step 20

* Write the following ICMP rule inside and click Save:
```
alert ICMP any any -> any any (msg:"ICMP Detected";sid:1000005)
```
* The rule monitors and alerts upon ICMP messages with any source and destination address, via any port.
* Note: The message can be customized, and the SID should be above 1000001.

## Step 21

* Search for CMD in the search bar and open it.

## Step 22

* Use the command ping 8.8.8.8 to generate an alert.

## Step 23

* Return to the pfSense web interface and navigate to Alerts.
* Note the alerts regarding the ICMP protocol.

# Task 4: Network Configuration Troubleshooting

## Step 1

* Right-click the network indicator icon and open the network and sharing center.

## Step 2

* Click the Ethernet connection.

## Step 3

* Click Properties.

## Step 4

* Double-click Internet Protocol Version 4

## Step 5

* Select manual configuration, and fill in the following information:
  * IP address: 10.0.0.2
  * Subnet mask: 255.0.0.0
  * Default gateway: 10.0.0.1
  * Preferred DNS server: 10.0.0.1
* Click OK in all the configuration windows.