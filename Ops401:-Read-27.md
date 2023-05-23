# Readings: Persistence
## Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

# Reading
## [PowerShell Empire No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

#### - ***While no longer maintained by its original creator as of writing, PowerShell Empire has been forked many times and was used by nation state actors from 2015-2019. The PowerShell Empire project is now actively maintained by BC Security. As you read this article, take note of its original purpose as well as the tactical advantages offered to its users.***
### ***What is one of the major advantages of PowerShell Empire?***

Powershell Empire uses encrypted communication with the command and control server and makes it difficult to detect its traffic. 

An adversary can use Empire to control an agrent planted on the compromised host and foward attacks. 
### ***What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?***
Hades: Olymipic Destroyer during 2018 of Winter Olympics in South Korea. 
FIN7: Cobalt Strike threat emulation software

Ryuk and BitPayment: campaign in 2018 
### ***What are the four main components needed to pull off an attack using PS Empire?***
***Listener***: Process which listens for a connection from the machine we are attacking. Helps Empire send look back to attacker's computer. 
***Stager***: Snippet of code that allows malicious code to be run via the agent on the compromised host. 
***Agent***: Program that maintains a connection between computer and compromised host
***Module***: Executes malicious commands, can harvest and escalate privileges. 
## Bookmark and Review
[Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)