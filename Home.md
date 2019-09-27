# Introduction
DCANT (Domain Credential Auditing & Notification Tool) is designed to help blue teams and defenders with auditing the passwords of Active Directory accounts in their network. As far as I'm aware, there are no commercially available tools, let alone open source and freely available ones that achieve what DCANT is able to. Not only do you want to test for weak credentials, you also want to notify users so they can change them. Believe it or not, weak credentials are still one of the biggest weak points in the majority of organization's TODAY. DCANT aims to help defenders mitigate this issue to the best of its abilities. Some reading this may also be familiar with Carrie Roberts' tool named (DPAT (Domain Password Audit Tool))[https://github.com/clr2of8/DPAT]. While these two tools may sound similar, I can assure you they are not. DCANT was designed with a specific set of goals in mind. I wanted it be an all-in-one tool for password auditing that would be easy for blue teamers to use. For the most part it is, aside from being able to dump the NT hashes stored in the NTDS.dit database file stored on a domain controller. These goals are:
* Crack NT hashes provided by user using the portable (Hashcat executable (64bit or 32bit))[https://hashcat.net/hashcat/]
* Inform end users that the password they are using is insufficient
* Compare results from a current audit to a past audit
* Force users to change their password the next time they login if the NT hash digest value obtained during the current audit matches the value in a past audit

## Requirements & Dependencies
Obtaining NT hashes from NTDS.dit database file
Hashcat portable executable
Internal SMTP mail server

## The Three Components of DCANT
### Main Window
The main windows is the central hub of DCANT. 
### Notification Console
### Compare Console

## Recommendations
Run DPAT along-side for statistical information



