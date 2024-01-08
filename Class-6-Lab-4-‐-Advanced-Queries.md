# Task: Create a Visualization Graph

## Step 1

* Start your Ubuntu machine, click Activities, search for the terminal, and open it.

## Step 2

* Use the command sudo /opt/splunk/bin/splunk start to start the Splunk daemon.

## Step 3

* Click the Firefox icon in the panel on the left, and browse to 127.0.0.1:8000.
* Sign in with username admin, and password Aa123456. 

## Step 4

* Click Search & Reporting. 

## Step 5

* Use the query source = "/var/log/auth.log" authentication failure | stats count as FailedLoginsCount by user to display all failed login attempts to the Ubuntu machine. Make sure to set the search time to All time. 

## Step 6

* Click Visualization to display the data in graph form.

## Step 7

* Click Column Chart and select the Pie chart.

## Step 8

* Use the query source = "/var/log/auth.log" authentication failure | stats count as FailedLoginsCount by user | search FailedLoginsCount > 3 to display users who failed to log in more than three times.