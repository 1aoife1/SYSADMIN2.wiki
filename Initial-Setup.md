
### SYS265 – Tech Journal

### Deliverable 6

# Initial Entry

This week focused on configuring a Windows Server domain environment using Active Directory, DNS, firewall rules, and remote management tools. The lab emphasized how authentication, DNS, and permissions must all function correctly for remote administration to work.

## Environment Configuration Notes

# Domain and Network

Domain: aoif.local

Network: 10.0.5.0/24

Authentication: Kerberos

Management: Server Manager with RSAT

### Systems

## fw01-aoife

IP: 10.0.5.2

Role: Firewall

Function: Controlled network traffic between domain systems


## ad01-aoife

IP: 10.0.5.5


Roles:

Active Directory Domain Services

DNS Server

Function: Domain controller and DNS host

mgmt01-aoife

IP: 10.0.5.10


Features:

RSAT

AD DS and LDS Tools

DNS Server Tools

DHCP Server Tools

File Services Tools

Function: Central administrative management system


wks01-aoife

IP: 10.0.5.100

Function: Domain-joined client system


RSAT and Remote Management

RSAT was installed on mgmt01-aoife

Used Server Manager for remote administration

Required:

Correct DNS resolution

Domain admin credentials

Proper security group membership

## Issue Encountered (Submission Comment Explained)

Logged into ad01-aoife using aoif-ADM instead of aoifADM

aoif-ADM did not have required domain admin privileges

Kerberos authentication failed

Server Manager could not add remote servers

DNS and network connectivity were functioning correctly

Issue resolved by logging in with the correct domain admin account

Topics to Learn More About
Kerberos Authentication

Ticket-based authentication

Dependency on DNS and account permissions

RSAT

Role in remote server management

Authentication and firewall requirements

Remote Server Management

Dependency on credentials, DNS, and group membership