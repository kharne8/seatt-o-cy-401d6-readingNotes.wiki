[The Pros and Cons of Network Intrusion Detection Systems](c/)

1. List 2 differences between firewalls and an IDS?
- Firewalls and IDS have different functions. Firewalls block or permit traffic based on pre-determined rules, while IDS detect and alert on potential threats based on traffic patterns. Firewalls are typically deployed at the network perimeter, while IDS can be deployed at various points within a network.


2. Under what circumstances would you choose a network-based IDS over a host-based IDS?
- Network-based IDS (NIDS) are useful for monitoring traffic on a network segment, especially in large or complex networks, while host-based IDS (HIDS) are better suited for monitoring individual systems or specific applications. NIDS are also useful for detecting threats that may not originate from a specific host.

3. Name 3 major drawbacks of NIDS?
- Some drawbacks of NIDS include the possibility of generating a high volume of alerts, which can lead to alert fatigue and cause important alerts to be missed. Fine-tuning rules to minimize false positives and negatives can also require a significant effort. Additionally, NIDS can only detect attacks that they are programmed to identify, making them vulnerable to new types of attacks.

