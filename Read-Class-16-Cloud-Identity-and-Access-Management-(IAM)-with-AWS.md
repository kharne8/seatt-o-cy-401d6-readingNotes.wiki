[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)
---

1. What were the three commands used for the attack?
- According to the pdf, the three commands used for the attack were:
``` 
http://169.254.169.254/iam/security-credentials
http://169.254.169.254/iam/security-credentials/*****-WAF-Role
AWS S3 list (aws s3 ls) and Sync (aws s3 sync s3://somebucket)
```

2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
- The misconfiguration of AWS components that allowed the attacker to access sensitive data was the misconfigured web application firewall that did not have the proper access control list rules to prevent the attacker from accessing the data. Also, the misconfigured S3 bucket permissions allowed the attacker to access the data without proper authentication.

3. What are two of the AWS Governance practices that could have prevented such an attack?
- Two of the AWS Governance practices that could have prevented the attack are:

a. Regular security audits and vulnerability assessments to identify and address misconfigurations, vulnerabilities, and weaknesses in the infrastructure and applications.

b. Proper access control policies and least privilege principles to limit access to sensitive data and resources only to authorized users and applications. This includes using AWS Identity and Access Management (IAM) roles, policies, and groups to manage access and permissions, as well as enforcing multi-factor authentication (MFA) for privileged accounts.