# Alerts

## What Is an Alert?

* An informative message
* Indicates a possible anomaly, threat, or attack
* Based on predefined criteria or rules
* Can be sent via email, SNMP, syslog, automatic scripts, or directly to situation management systems

## Alert Generation

* Monitor Events
  * Suspicious events in an organization trigger alerts that are handled by a security operations center (SOC) team.

* One or More Events
  * Alert-generating products have built-in alerts that have been tested in active systems.

## Types of Alerts

* Internal/External Attacks
* Compromised User Accounts and Workstations
* Abuse of Privileges
* Fraud

## Alert Flow

* Log Inspection - Identify malicious activity from logs.
* Rule Definition - Create a rule to match the specific behavior.
* Rule Testing - Verify that the rule matches the attack pattern.
* Fine Tuning - Reduce false positives by fine-tuning the alert.
* Production - The alert is ready and waits to be triggered by an attacker.

## Aggregation Alerts

* Consolidate logs with identical content in predefined fields and specific time frames
* Detect attacks like brute-force and port scanning

## Correlation Alerts

* Alerts from different events, correlated to a single result
* Indicate similar suspicious behavior among various system products

# Trends & Dashboards

## Anomaly Exploration

* Studies environment trends
* Looks for any deviation from the norm
* Detects suspicious behavior
* Uses a timeline to study behavior

## Real-Time Anomaly

![Real-Time Anomaly](https://github.com/Justin-Boyd/CIT-Class/blob/main/images/Real-Time%20Anomaly.png)

* The query in the example above will display scanned logs of a website and report if the response was the 403 or 404 code more than 100 times, over a period of five minutes.

## Dashboards

* Various dashboards can be created in Splunk.
* Granular dashboard configuration via SPL or XML
* Splunk has plugins for certain types of dashboards.

## Event Dashboard

![Event Dashboard](https://github.com/Justin-Boyd/CIT-Class/blob/main/images/Event%20Dashboard.png)

* The example above shows a graph line dashboard that covers a single day.

# SOAR Introduction

## What is SOAR?

* Designed to reduce the need for human intervention during IR
* Receives incidents from various systems (not just SIEM)
* Executes automations as incident response functions
* Security Orchestration, Automation, and Response (SOAR)

## How SOAR Works

* Like SIEM, SOAR receives events from multiple sources.
* SOAR automates actions upon detection of specific events.
* A SOAR stack is a data structure that stores a collection of objects to improve security operation efficiency.

## SOAR Benefits

* Reduces response time to incidents
* Saves time and money

# SOAR Capabilities

## SOAR Features

* Security Incident Response
  * SOAR includes tools that respond to security-related incidents.

* Security Operation Automation
  * Repetitive tasks can be automated to handle security incidents faster.

## Incident Case Management

* Open and close cases without human intervention
* Integrate with other case management systems
* Some SOAR solutions use a ticketing method.

## Triage & Identification

* A way to identify and prioritize alerts
* SOAR triage is used in addition to the triage performed by the SIEM platform.
* Solves the issue of what is considered critical

## Automation & Playbooks

* A flow of actions designed to reduce the need for human intervention in repetitive tasks
* Playbooks can be fully automatic or defined to require human intervention at critical decision-making points.
* Playbooks work with conditions for many types of scenarios. 