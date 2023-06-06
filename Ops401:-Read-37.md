# Readings: Automated AppSec with ZAP
Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

# Reading
[Getting Started with Zed Attack Proxy](https://www.zaproxy.org/getting-started/)

#### ***What are the three common stages of the Penetration Testing process and what tasks are performed at each one?***
**Explore** – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.


**Attack** – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.

**Report** – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.
#### ***Explain a “main-in-the-middle proxy” in non-technical terms.***

stands between tester/user's browser and the web application (website) so that it can intercept and inspect messages between browser and web application. Allows the contents to be modified if needed and then forwards packets on to the destination.
#### ***What are the 2 spiders available for use in ZAP?***

* **ZAP Spider**

* **ZAP AJAX Spider**
#### ***What situations are they best suited for?***
**ZAP Spider**: discovers links by examining the HTML in responses from web application. Fast but not effective when exploring an AJAX web application that generates links with JavaScript. 

**ZAP AJAX Spider**: More effective. Explores web application by invoking browsers; follows link that has been generated. Much slower, requires additional configuration for use in a "headless" environment. 
Bookmark and Review

[Python Tools for Cyber](https://hackersonlineclub.com/python-tools/)