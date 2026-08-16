# AWS IAM Users, Groups & Least Privilege

## Overview
Created multiple IAM users with different permission levels to demonstrate the principle of least privilege.

## What I Did
1. Created an IAM user `sajjad-admin` with full AdministratorAccess
2. Created a group `admins` and attached the AdministratorAccess policy
3. Created an IAM user `s3-readonly-user` with only S3 read access
4. Created a group `s3-readers` and attached AmazonS3ReadOnlyAccess policy
5. Logged in as each user to verify permissions
6. Confirmed `s3-readonly-user` was denied EC2 access — least privilege enforced

## Key Concepts Demonstrated
- **Least Privilege:** Users get only the permissions they need, nothing more
- **IAM Users:** Individual identities with unique credentials
- **IAM Groups:** Collections of users sharing the same permissions
- **IAM Policies:** JSON documents defining what actions are allowed or denied
- **Root Account:** Never used for daily tasks — IAM users are created instead

## Interview Talking Points
- Always use IAM users, never the root account for daily work
- Attach policies to groups, not directly to users — easier to manage at scale
- Least privilege reduces blast radius if credentials are compromised
- IAM is global — not tied to any specific AWS region

## AWS Services Used
- **IAM** — Identity and Access Management
- **IAM Policies** — AdministratorAccess, AmazonS3ReadOnlyAccess
