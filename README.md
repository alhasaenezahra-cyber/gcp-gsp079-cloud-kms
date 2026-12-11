# Google Cloud KMS | Data Encryption and Audit Logging (GSP079)

**Platform:** Google Skills  
**Lab:** Getting Started with Cloud KMS (GSP079)  
**Completed:** 10 December 2026  
**Result:** 100% — Passed

## Project overview

This hands-on cloud security lab demonstrates how to protect sample financial documents using Google Cloud Key Management Service (Cloud KMS), Cloud Storage, Identity and Access Management (IAM), and Cloud Audit Logs. All activities took place in a temporary, authorised training project using synthetic data.

## Architecture

![Cloud KMS encryption workflow](diagrams/cloud-kms-workflow.svg)

## Practical workflow

I used a symmetric Cloud KMS key to encrypt a synthetic document before uploading the ciphertext to Cloud Storage. I decrypted the sample and checked that the original plaintext was recovered. I then practised batch encryption and upload with synthetic files.

I compared the permissions for key administration and key use, and reviewed key creation and IAM changes in Logs Explorer.

## Security controls

- **Confidentiality:** encrypted the synthetic documents before uploading ciphertext.
- **IAM:** compared the KMS Admin and CryptoKey Encrypter/Decrypter roles at key-ring scope. These were granted to the temporary lab identity for this exercise; production access should follow least privilege and separation of duties.
- **Auditability:** examined recorded key-ring events, including `CreateKeyRing` and two `SetIamPolicy` actions. These are administrative events; their presence does not prove that all cryptographic operations were logged.
- **Validation:** decrypted the single encrypted sample successfully and read the original text.
- **Data handling:** Base64 is encoding, not encryption. Access tokens were not printed using verbose HTTP debugging.

## Tools and technologies

Google Cloud Console · Cloud Shell (Bash) · gcloud CLI · Cloud KMS REST API · curl · jq · Base64 · Cloud Storage · IAM · Logs Explorer

## Completion evidence

The Google Skills activity record shows 100% and Passed. See the [completion summary](evidence/completion-summary.md).

## Lessons learned

- A key ring groups related cryptographic keys; a CryptoKey is a logical key with versions.
- Key administration and cryptographic usage are distinct access capabilities.
- Encryption and decryption are key-backed operations; Base64 alone does not provide confidentiality.
- Audit logs help establish which recorded actions occurred, by whom, on which resource and when.
- In production, assess key rotation, recovery requirements, audit-log configuration, and appropriate encryption architecture. Direct KMS encryption in this lab is a learning exercise, not a production backup system.

## References

- [Google Skills: Getting Started with Cloud KMS (GSP079)](https://www.skills.google/focuses/1713?parent=catalog)
- [Cloud KMS IAM](https://docs.cloud.google.com/kms/docs/iam)
- [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit)

## Acknowledgements and disclaimer

This independent portfolio documents personal learning from the guided Google Skills lab *Getting Started with Cloud KMS* (GSP079). All practical work took place in an authorised training project with synthetic data. Google and Qwiklabs retain ownership of their respective trademarks and training materials.
