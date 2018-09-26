creating an AMI with encrypted volumes. I do this and modify the cloudformation template included in this repo to point to my private AMI versions for usage so all systems have full disk encryption.
1. In the source account, create an EBS-backed custom AMI starting from a public AWS AMI in the source region.
2. Add your encrypted EBS snapshots to the custom AMI, and give the target account access to the KMS encryption keys.
3. Share your encrypted snapshots with the target account.
4. Copy the snapshots to the target region and re-encrypt them using the target account’s KMS encryption keys in the target region.
5. Have the target account create an AMI using the encrypted EBS snapshots in the target region. 

  `aws ec2 copy-image --source-region us-east-1 --source-image-id ami-123abc456 --region us-east-1 --name "windows2k16-encrypted" --encrypted`