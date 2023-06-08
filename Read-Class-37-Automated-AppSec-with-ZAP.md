[Getting Started with Zed Attack Proxy](https://www.zaproxy.org/getting-started/)
---

1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?
- The penetration testing process typically consists of three common stages, which are:
  * Pre-engagement: Scope Definition: Scope Definition > Information Gathering > Rules of Engagement > Authorization
  * Engagement: Vulnerability Scanning > Exploitation > Privilege Escalation > Post-Exploitation
  * Post-engagement: Analysis of Findings > Report Generation > Debriefing > Remediation Support

2. Explain a “main-in-the-middle proxy” in non-technical terms.
- A "man-in-the-middle proxy" in the context of a kitchen is like having a cook positioned between the customer and the food preparation area. The cook intercepts and controls the communication, manipulating ingredients or recipes without the customer's knowledge or consent. This allows the cook to monitor, modify, or even tamper with the food before it reaches the customer.

3. What are the 2 spiders available for use in ZAP?
- ZAP (Zed Attack Proxy) offers two spiders for web application scanning: the traditional spider and the AJAX spider. The traditional spider explores and maps the application's structure, while the AJAX spider is designed to handle web applications that heavily rely on JavaScript and asynchronous requests.

4. What situations are they best suited for?
- 
The traditional spider in ZAP is best suited for scanning and mapping the structure of standard web applications without complex JavaScript interactions. On the other hand, the AJAX spider is more suitable for thoroughly testing web applications that heavily rely on AJAX, JavaScript, and asynchronous requests for dynamic content rendering.