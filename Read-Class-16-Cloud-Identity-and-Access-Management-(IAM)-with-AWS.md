[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)
---

1. What were the three commands used for the attack?
- According to the pdf, the three commands used for the attack were:
>>> aws s3 ls s3://<bucketname> --no-sign-request
>>> aws s3 cp s3://<bucketname>/<filename> <localfile> --no-sign-request
>>> aws iam get-user –-user-name keytest


2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
- 

3. What are two of the AWS Governance practices that could have prevented such an attack?
- 