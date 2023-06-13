[What is a sniffing attack and how can you defend it?](https://www.greycampus.com/blog/information-security/what-is-a-sniffing-attack-and-how-can-you-defend-it)
---

1. Explain a Sniffing attack using non-technical terms.
- Imagine a restaurant kitchen, a sniffing attack would be like a sneaky intruder who quietly lurks around, eavesdropping on conversations and gathering secret recipes without being noticed. Now think about the packets of information as the dishes that are being served, the intruder uses special tools to intercept the dishes to get as much information as possible, while the dishes are flowing through the kitchen's stations. To defend against this threat, you can give selective privilege to those who have access to your recipes, who are allowed to certain areas of the kitchen, and most importantly to stay vigilant to keep the flavors of your kitchen safe.

2. What are the two types of sniffing attacks and what are some pros and cons of each approach?
- Passive Sniffing:
  * Pros: Passive sniffing is more discreet as it involves silently observing network traffic without actively participating or sending any additional packets. It can be harder to detect compared to active sniffing.
  * Cons: Passive sniffing is limited in terms of the information it can gather. It can only capture data that is transmitted without encryption, and it cannot manipulate or inject packets into the network.

- Active Sniffing:
  * Pros: Active sniffing allows the attacker to not only intercept but also modify or inject packets into the network. This provides more control and potential for manipulation, such as altering data or launching additional attacks.
  *Cons: Active sniffing is more noticeable and can raise alarms within the network. It requires the attacker to send packets and participate actively, increasing the chances of being detected by intrusion detection systems or network administrators.

3. How does encryption protect traffic against sniffing attacks?
- Encryption protects data by converting it into an unreadable form using cryptographic algorithms. It ensures the confidentiality of information, maintains data integrity by detecting tampering attempts, and provides authentication to verify the identity of communicating parties. Encrypting traffic makes intercepted data useless to attackers attempting sniffing attacks, securing sensitive information and communications.