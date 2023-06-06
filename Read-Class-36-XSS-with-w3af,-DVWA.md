[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)
---

1. Explain how a cross-site scripting attack works in non-technical terms.
- A cross-site scripting attack is like a contaminated ingredient sneaking into your kitchen. It's when an attacker injects malicious code into a website, just like a harmful substance added to your food. When users visit the compromised website, their browsers unknowingly execute this code, allowing the attacker to gain unauthorized access, steal data, or manipulate the website's content—similar to how the tainted ingredient can harm your health or alter the taste of your dishes.

2. What are the three types of XSS attacks?
- The three types of XSS attacks are:

  * Stored XSS (Persistent XSS): In this type of attack, the malicious script is permanently stored on the target website's server, such as in a database or message board. When a user accesses the infected page, the script is served from the server and executed by their browser.

  * Reflected XSS (Non-persistent XSS): In a reflected XSS attack, the malicious script is embedded in a URL or input field of a vulnerable website. When the user clicks on a manipulated link or submits a form, the script is reflected back in the response and executed by their browser.

  * DOM-based XSS: This type of XSS attack involves manipulating the Document Object Model (DOM) of a web page. The malicious script targets the client-side script (usually JavaScript) in the browser and alters the DOM elements, leading to script execution and potential exploitation.                   

3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
- If an attacker successfully exploits an XSS vulnerability, they can perform various malicious actions. They can steal sensitive user information, such as login credentials or personal data. They can also manipulate website content, deface the site, redirect users to malicious websites, or execute further attacks, potentially compromising the security and privacy of users

4. What are some security controls that can be implemented to prevent XSS attacks?
- Some security controls to prevent XSS attacks include implementing input validation and sanitization to ensure that user-provided data is safe, encoding output to prevent script execution, and using security headers such as Content Security Policy (CSP) to restrict the types of content that can be loaded by the website.