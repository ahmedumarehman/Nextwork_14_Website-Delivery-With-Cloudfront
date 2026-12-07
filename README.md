<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Website Delivery with CloudFront

**Project Link:** [View Project](https://nextwork.ai/projects/c1513937-a6bf-53e9-9512-a7d466c0e79c)

**Author:** Ahmed Umar Rehman

---

### `Nov 15 12:14 PM` Signed in to the AWS Management Console

First, I opened the AWS Management Console and clicked the option to sign in. I arrived at the Console home page in the eu-north-1 region, which left me ready to start navigating through the services needed for the project.

### `Dec 7 5:18 PM` Consulted ChatGPT for S3 permissions

I opened ChatGPT and searched for my project to get help with required S3 permissions and policy structure.

### `Dec 7 5:25 PM` Copied S3 policy code

I copied the JSON policy code with s3:ListBucket and s3:PutObject permissions for my S3 bucket.

### `Dec 7 5:27 PM` Pasted policy into code editor

I pasted the JSON policy into the code editor in the AWS IAM console.

### `Dec 7 5:30 PM` Saved S3 policy JSON

I pressed save in the policy editor, but hit an issue with the policy details form.

### `Dec 7 5:30 PM` Added policy description and name

I pasted the description into the description field and entered the policy name NextWorkS3WebsiteAccess.

### `Dec 7 5:31 PM` Created NextWorkS3WebsiteAccess policy

I created the new customer managed policy named NextWorkS3WebsiteAccess.

### `Dec 7 5:39 PM` Attached S3 policy to IAM user

I ticked NextWorkS3WebsiteAccess and attached the new policy to the ahmedumar-iam-admin user in the IAM console.

### `Dec 7 5:41 PM` Prompted Claude to generate website files

I prompted Claude to create index.html, style.css, and script.js files for the website so I could easily manage them in AWS.

### `Dec 7 5:45 PM` Downloaded generated website files

I clicked to download the generated index, style, and script files to my local machine.

### `Dec 7 5:48 PM` Pasted CloudFront policy JSON

I pasted the JSON policy code for CloudFront permissions into the code editor.

### `Dec 7 5:49 PM` Named CloudFront access policy

I typed in the policy name NextWorkCloudFrontAccess and added the description allowing management of CloudFront distributions.

### `Dec 7 5:49 PM` Created NextWorkCloudFrontAccess policy

I completed creating the NextWorkCloudFrontAccess policy.

### `Dec 7 5:49 PM` Attached CloudFront policy to user

I ticked NextWorkCloudFrontAccess and attached it to the IAM user.

### `Dec 7 5:55 PM` Pasted WAF permissions policy JSON

I pasted the JSON policy code containing wafv2:CreateWebACL actions into the code editor.

### `Dec 7 5:55 PM` Named WAF permissions policy

I typed in the policy name NextWorkWAFPermissions.

### `Dec 7 5:56 PM` Attached WAF permissions policy

I ticked NextWorkWAFPermissions and attached the WAF permissions policy to the IAM user to bypass verification errors.

### `Dec 7 6:01 PM` Pasted CloudFront tagging policy JSON

I pasted the JSON policy code for cloudfront:TagResource into the code editor.

### `Dec 7 6:01 PM` Named CloudFront tagging policy

I typed in the policy name NextWorkCloudFrontTagging to allow tagging distribution resources.

### `Dec 7 6:02 PM` Removed unused IAM policies

I ticked several unused policies and clicked remove policies to clear quota restrictions and make room for new permissions.

### `Dec 7 6:02 PM` Attached CloudFront tagging policy

I ticked NextWorkCloudFrontTagging and attached it to the IAM user.

### `Dec 7 6:04 PM` Pasted WAF read policy JSON

I pasted the JSON policy code containing wafv2:GetWebACL and wafv2:ListWebACLs actions into the code editor.

### `Dec 7 6:04 PM` Named WAF read policy

I typed in the policy name NextWorkWAFReadPermissions and added the description.

### `Dec 7 6:04 PM` Attached WAF read policy to user

I ticked NextWorkWAFReadPermissions and attached the new read policy to the IAM user.

### `Dec 7 6:21 PM` Configured OAC and S3 bucket policies

I asked AI about the bucket policy and configured OAC and bucket policies to allow CloudFront to securely retrieve content from the S3 bucket.

### `Dec 7 6:22 PM` Verified website URL and submitted result

I retrieved the CloudFront distribution domain URL, tested loading the website, and submitted the successful result confirming the website loads properly.
