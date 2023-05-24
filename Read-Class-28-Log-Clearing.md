[Log Tampering 101](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)
---

1. Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.
- To make sure that neither them or whoever is working in the computer find out they are or were in the computer. 

2. What are three methods by which you can clear logs in a Windows system?
- Logs can be clear through Event Viewer, Command Promt, and through PowerShell.

3. What are the four steps in the process of covering your tracks.
- The four steps are:
  * Initial Access clean done by deleting log files, wiping command histories, clearing browser caches, or removing any tools or malware used during the intrusion.
  * Log tampering or deleting or modifying log entries, injecting false entries, or obfuscating critical information that could reveal the attacker's activities.
  * Privilege Escalation and Lateral Movement, once unauthorized access is obtained, attackers may seek to elevate their privileges or move laterally within the network to gain broader access to valuable resources. This step involves exploiting vulnerabilities, escalating privileges, and using various techniques to move laterally, such as exploiting trust relationships, compromising additional systems, or utilizing compromised credentials
  * Data and Trail Erasure, attackers focus on erasing any remaining evidence or traces of their activities. This may involve deleting files, modifying timestamps, wiping system logs, removing any backdoors or persistence mechanisms they installed, and securely deleting any temporary or cached data.