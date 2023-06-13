[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)
---

1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
- The six credential-gathering techniques are:
  * Pass-the-Hash
  * Pass-the-Ticket
  * Over-Pass the Hash
  * Golden Ticket
  * Silver Ticket
  * Kerberos Password Change (Kerberoasting)

- Two of these techniques:

  * Pass-the-Hash (PtH): When a user logs into a Windows system, their password is converted into a hash value and stored in memory. Mimikatz can extract these hashed credentials from memory and then use them to authenticate as the targeted user without needing to know the actual password. By mimicking a legitimate user, attackers can gain unauthorized access to resources or escalate their privileges.

  * Golden Ticket: Mimikatz can create forged Kerberos tickets, known as Golden Tickets, by leveraging a compromised domain controller's KRBTGT account password hash. The Golden Ticket allows attackers to impersonate any domain user and authenticate themselves as a domain administrator. This grants them unrestricted access and control over the domain, bypassing traditional authentication mechanisms. 

2. What are four ways we can defend against Mimikatz attacks? Explain how two of the mitigations can stop Mimikatz.
- Four ways to defend against Mimikatz attacks:

  * Regular Patching and Updates: Keep your systems and applications up to date with the latest security patches and updates. 

  * Least Privilege Principle: Follow the principle of least privilege, which means granting users the minimum level of access required to perform their tasks.

  * Credential Hygiene and Management: Implement strong password policies and encourage users to adopt secure password practices. This includes using complex and unique passwords, avoiding password reuse, and enforcing regular password changes. Additionally, consider implementing multi-factor authentication (MFA) to add an extra layer of security. MFA requires users to provide additional verification, such as a one-time password or biometric data, reducing the effectiveness of stolen credentials.

  * Monitoring and Detection: Implement robust monitoring and detection mechanisms to identify suspicious activities and potential Mimikatz attacks. Use security solutions that can monitor the network, system logs, and endpoint activities for signs of credential theft or abnormal behavior. Look for indicators such as multiple failed login attempts, unusual privilege escalations, or unauthorized access attempts. By promptly detecting and responding to these signs, you can mitigate the impact of a Mimikatz attack.
