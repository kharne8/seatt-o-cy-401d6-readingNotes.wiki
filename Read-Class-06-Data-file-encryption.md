[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)
---

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
 - To preserve the three elements of the CIA triad (confidentiality, integrity, and availability) for a company’s file server, you could take the following measures:
   * Confidentiality: Ensure that access to sensitive information is restricted to authorized personnel only by implementing access controls and encrypting sensitive data.

   * Integrity: Use hashing algorithms to verify the integrity of the data stored on the server, and implement backup and recovery procedures to ensure data can be restored in case of corruption or loss.

   * Availability: Ensure that the file server is always available to authorized users by implementing redundancy and failover mechanisms, and regularly monitoring the server’s performance and capacity.

2. Explain how hashing verifies data integrity using non-technical terms.
- Hashing is a way to verify that data hasn't been changed or corrupted during transmission or storage. Imagine you want to send a package to a friend, and you want to make sure the package hasn't been tampered with during transit. You could put a seal on the package with a unique mark that only you and your friend know. When your friend receives the package, they can check the mark to see if it matches the one you sent. If it matches, your friend can be confident that the package hasn't been opened or altered. Similarly, when data is hashed, a unique digital signature is generated that can be used to check if the data has been tampered with.

3. How is hashing and encryption different?
- Hashing and encryption are two different concepts. Hashing is a one-way process that generates a fixed-length digital signature of data, while encryption is a two-way process that scrambles data using a key to make it unreadable to unauthorized parties. The main difference is that once data is hashed, the resulting digital signature cannot be reversed to recover the original data, while encrypted data can be decrypted using the correct key to recover the original data. Hashing is commonly used for verifying data integrity, while encryption is used for protecting data confidentiality.