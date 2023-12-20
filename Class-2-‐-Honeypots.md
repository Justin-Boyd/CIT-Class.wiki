# Introduction to Honeypots

## What Is a Honeypot?

* Decoy devices meant to lure attackers (such as APT)
* Service or OS implementation
* Alerts are triggered when an attacker touches the trap.

## Honeypot Attributes

* Deliberately vulnerable information
* Logs the attacker’s actions
* Identifies and defends against APT
* Catches the bad guys in the act

## Honeypot Aims

**Analysis**
* Analyze the attacker’s movement and gain insight into the attacks

**Collection**
* Collect forensic data needed to improve security methods

## How Do They Work?

* Simulate the behavior of a real system
* Placed in accessible network areas
* Have intentional security flaws
* The security flaws may be a lack of security updates or unnecessarily enabled services

# Honeypot Strategy

## Production Honeypots

* Emulate real production systems
* Emulate services or operating systems
* Learn the way attackers exploit vulnerabilities
* Minor or no false positives

## Research Honeypots

* Not meant for direct security value
* Can be used to research possible future threats
* Complex deployment and maintenance
* Not generally used by commercial organizations
* The research helps gather information about a hacker’s methods.

## Honeypot Interactions

**Low interaction**
* Provides limited access and covers specific ports and services

**High interaction**
* Emulates a complete system and monitors all performed actions

## Honeypot Architecture

![Honeypot Architecture](https://github.com/Justin-Boyd/CIT-Class/blob/main/images/Honeypot%20Architecture.png)

* Place honeypots in locations with the highest potential of misleading an attacker

# Honeytokens

## Introduction to Honeytokens

* Fake IT resources
* Designed to attract the attacker’s attention
* Typically found in public areas (websites, documents, etc.)
* Honeytokens may include hidden user credentials, email addresses, and fake webpages.

## Honeytoken Types

1. Bogus email addresses
2. False database data
3. Forged executable files
4. Phone home embedded links
5. Web beacons
6. Browser cookies

## Canary Traps

* Used to identify internal data leakers
* An almost identical copy of a document
* Leaked data is traced to the receiving person.
* Changes in the documents are tailored to the recipient.

# Honeypot Products

## Commercial Honeypot Vendors

* Attivo ThreatDefend
* TrapX DeceptionGrid
* Acalvio ShadowPlex

## Open-Source Honeypot: Dionaea

* Open-source, low-interaction, server-side honeypot
* Emulates complete vulnerable devices
* Its main purpose is to make a copy of the malware.

## Open-Source Honeypot: HoneyDrive

* Virtual Xubuntu Desktop 20.04.4 appliance
* More than 10 pre-installed honeypot packages
* Includes scripts and utilities

## Modern Honey Network (MHN)

**MHN**
* Open-source platform for honeypot management
* Collects and analyzes honeypot data

**Quick deployment**
* Leverages existing open-source tools (Kippo, Suricata, etc.)

# Valhala Honeypot

## Valhala Introduction

* A honeypot that operates in Windows OS
* Known for its ease of use
* Supports various protocols, such as HTTP, FTP, Finger, SMTP, POP3, Telnet, etc.

## Valhala Features

* Medium-interaction type of a honeypot
* Easy to configure; no need to be an expert
* Can include real files for a more authentic feel

## Valhala Configuration

* In Valhala, the white pane displays generated records.
* Options define the internal application settings.
* Server Config defines the honeypot services.

![Valhala Configuration](https://github.com/Justin-Boyd/CIT-Class/blob/main/images/Valhala%20Config.png)

## Valhala Verification

![Valhala Verification](https://github.com/Justin-Boyd/CIT-Class/blob/main/images/Valhala%20Verification.png)

* The green honeypots are active.

# Evasion

## Evasion in a Sentence

“Knowing where the trap is—that’s the first step in evading it.”

**—Frank Herbert, Dune**

## Banner Grabbing

**Misconfigured honeypots**
* May reveal names and versions upon connection

**Banner grabbing**
* The banner grabbing method may reveal the honeypot’s existence.

## Check the Uptime

* The uptime of a device may indicate it is a honeypot.
* You can detect a honeypot by noting its exceptionally long or short uptime.

## Vendor Signature

* Many honeypots include well-known files.
* Kippo has a file called Kippo.cfg.
* If an attacker discovers this file, the honeypot cover may be divulged.

## Enticing Vulnerabilities

* If it’s too good to be true, don’t believe it.
* Lots of vulnerabilities
* A honeypot’s design should be as real as possible.