# Port Scan Incident Analysis

## Raw Scan Result
631/tcp open ipp

## Incident Description

A port scan was performed on the local machine using Nmap.  
The scan identified an open service on port 631/tcp (IPP - Internet Printing Protocol).

## Why this is important

Open ports represent potential attack surface.  
Even local services can be relevant in security analysis and should be reviewed.

## Analysis

Port 631 is used by CUPS (Common UNIX Printing System).  
This service is responsible for printing operations on Linux systems.

In this case, the service is running locally and is not exposed externally.  
However, it is still part of the system attack surface and should be considered during security assessment.

## Incident Type

Reconnaissance (Port Scanning)

## Recommendations

- Disable unused services if they are not required  
- Restrict access to services using firewall rules  
- Regularly monitor open ports and running services




---

## Incident 2: SSH Brute Force Attempt

## Raw Scan / Logs
Failed password for invalid user admin from 192.168.56.105 port 45322 ssh2
Failed password for invalid user admin from 192.168.56.105 port 45324 ssh2
Failed password for invalid user admin from 192.168.56.105 port 45326 ssh2
Multiple authentication failures detected within a short time period

---

## Incident Description

Multiple failed SSH authentication attempts were detected on the system from a single IP address.

The attacker tried different common usernames such as "admin", "root", and "test".

---

## Why this is important

This pattern is typical for a brute force attack targeting SSH services.

Repeated login attempts can indicate automated password guessing tools.

---

## Analysis

The activity suggests an SSH brute force attempt from IP 192.168.56.105.

The attacker is likely attempting to gain unauthorized access by guessing credentials.

---

## Incident Type

Credential Access Attempt (SSH Brute Force)

---

## Recommendations

- Disable root login via SSH  
- Use strong password policies or SSH keys  
- Enable fail2ban or similar protection tools  
- Restrict SSH access to trusted IP addresses








