# QUnionize
## Problem

To set up a Works Council (Betriebsrat), a collective should elect some number of its members, depending on amount of workers. 

To make an election, some minimum of workers who agree to unionize has to be achieved.

The issue is that bosses tend to prevent Works Council elections by preventive firing of organizers. 
How can we:

* keep organizers unknown to the point when elections are announced?
* verify organizers for being real workers and not management/HR people

Proposed Solution:

1. an App storing users KeyPair to login in the system and to mark other users as verified
2. a service for mapping users to companies/locations, tracking existing organizers and their verification level

# Sequences

### Account creation

[account_creation.plantuml](https://github.com/andm-twc/qunionize/blob/main/doc/uml/account_creation.plantuml)
![Account Creation sequence](https://github.com/andm-twc/qunionize/blob/main/doc/uml/account_creation.png)

### Level-1 Verification

[verification_level1.plantuml](https://github.com/andm-twc/qunionize/blob/main/doc/uml/verification_level1.plantuml)
![Level-1 Verification](https://github.com/andm-twc/qunionize/blob/main/doc/uml/verification_level1.png)

### Level-2 Verification

[verification_level2.plantuml](https://github.com/andm-twc/qunionize/blob/main/doc/uml/verification_level2.plantuml)
![Level-2 Verification](https://github.com/andm-twc/qunionize/blob/main/doc/uml/verification_level2.png)

### Getting Workplace Report

[workplace_report.plantuml](https://github.com/andm-twc/qunionize/blob/main/doc/uml/workplace_report.plantuml)
![Workplace Report](https://github.com/andm-twc/qunionize/blob/main/doc/uml/workplace_report.png)

# Current Challenges

## Company Name/Location matching

Some validation to avoid different names for the same company location should be provided by the server.

## Cryptography

Currently, the prototype uses libQGPGME library, based on GPGME for doing key-related operation.
Looks like this library is not available for Android. In the future, we might have to use some other solution for cryptographic operations.