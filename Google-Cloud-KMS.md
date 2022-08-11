Porcupass uses Google Cloud's Key Management System to handle our encryption and storage of user's encryption keys.

# What is Google Cloud KMS?
> Cloud Key Management Service (Cloud KMS) is a cloud-hosted key management service that lets you manage encryption for your cloud services the same way you do on-premises. You can generate, use, rotate, and destroy cryptographic keys. Cloud KMS is integrated with Identity and Access Management (IAM) and Cloud Audit Logs so you can manage permissions on individual keys, and monitor how they are used.

# Identity and Access Management (IAM)
> Identity and Access Management (IAM) lets administrators authorize who can take action on specific resources, giving you full control and visibility to manage Google Cloud resources centrally.

# What does Porcupass use GKMS for?
> Porcupass utilizes GKMS for encryption of user's data and storage of user's encryption keys in order to keep them separate from our main database.

# To what standards do the keys comply?
Keys generated in Cloud KMS and the cryptographic operations performed with those keys comply with Federal Information Processing Standard (FIPS) publication [Security requirements for cryptographic modules 140-2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-2.pdf).

# 

