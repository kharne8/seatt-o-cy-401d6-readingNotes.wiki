[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
---

1. What are some of the IoCs that GuardDuty can detect?
- GuardDuty can detect various indicators of compromise (IoCs) like communication with known bad IP addresses, unusual API calls, unusual DNS requests, unusual remote port activity, and others. Additionally, it can detect compromised instances and unauthorized user activity.

2. What are some of the data sources which GuardDuty can use?
- GuardDuty can use multiple data sources like AWS CloudTrail event logs, Amazon VPC Flow Logs, and DNS logs to detect potential threats and suspicious activity.

3. How does GuardDuty use access behavior to spot potential malicious activity?
- GuardDuty uses access behavior to spot potential malicious activity by analyzing user and entity behavior and identifying any deviations from the normal baseline behavior. For example, if a user suddenly starts accessing a large number of S3 buckets or if an instance starts making API calls to a service it doesn't usually access, GuardDuty would alert on this anomalous behavior. GuardDuty also uses machine learning algorithms to analyze historical data and identify patterns of behavior that may be indicative of malicious activity.