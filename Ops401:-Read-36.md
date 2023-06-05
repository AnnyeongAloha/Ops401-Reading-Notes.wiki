Readings: XSS with w3af, DVWA
Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

# Reading
[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

### Explain how a cross-site scripting attack works in non-technical terms.
Cross-site scripting allows an attacker to compromise the interactions that users ahve with a vulnerable application. Allows an attacker to circumvent the same origin policy, designed to segregate different websites from each other. 
### What are the three types of XSS attacks?
#### ***Reflected XSS***, where the malicious script comes from the current HTTP request.
#### ***Stored XSS***, where the malicious script comes from the website's database.
#### ***DOM-based XSS***, where the vulnerability exists in client-side code rather than server-side code.
### If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
* impersonate or masquerade as the victim user
* carry out any action that the user is able to perform
* Read any data that user is able to access 
* Capture user's login credentials 
* Perform virtual defacement of the web site
* Inject trojan functionally into web site
### What are some security controls that can be implemented to prevent XSS attacks?
* Filter input on arrival
* Encode data on output
* Use appropriate response headers
* Content Security Policy
# Bookmark and Review
[Security Report for In-Production Web Applications](https://www.rapid7.com/globalassets/_pdfs/whitepaperguide/rapid7-tcell-application-security-report.pdf)