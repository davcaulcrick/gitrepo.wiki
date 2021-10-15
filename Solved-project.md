**Documentation Overview GROUP 1** 

Problem Statement : Our Manager realized we have some unencrypted buckets and asked for a remediation on these buckets to ensure their security. Here are the following steps taken towards the remediation. 

Problem Identification (Because this is a puesdo/test scenario we have to look into console and create S3 buckets; some with encryption and others without encryption.

<details>![image](uploads/aa4f7c9c1313c8b5694e9995ac2337a7/image.png)<summary>Click to view architecture</summary></details>

- **Step 1** – log into your [AWS console](https://aws.amazon.com/console/)

- **Step 2** – Create s3 buckets to fit the scenario (GRP 1 created 4 buckets -2 encrypted , 2 not encrypted). To create an s3 bucket, search for s3, open it and click on create bucket, then put in your specifications for the bucket. If this is your first time creating buckets, check this [s3 bucket documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html) on how to create it.

**Remediation** 

The remediation of the unencrypted bucket was done using AWS config which was called by a lambda function. AWS config identified the unencrypted bucket and lambda function was used to access s3 and change these buckets into encrypted buckets. Find the remediation steps below
- **Step 1** – Create an AWS [config rule](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_use-managed-rules.html) for encryption.

- **Step 2** – Add AWS managed rule & search for the rule you want to add in there (For our remediation we used `s3-bucket-server-side-encryption enabled`. Once the rule is created Config gets all the non-compliant buckets from s3.
<details>![image](uploads/692a58014b07ab0c16f23c70c362d526/image.png)<summary>Click to view image</summary></details>
 
- **Step 3** – Now create a new lambda function and author from scratch. Provide a name for the function. Also select a language to use to write the function(java, python, c++, node.js). For this documentation we used python 3.6.
<details>![image](uploads/84befcd59dd3d1dcfe4654330bc0eee1/image.png).<summary>Click to view creation page</summary></details>


> For you to start your code in python, you have to import boto3 client library and Json library.
>>`import boto3`
>>>`import json`
>>>> " Write your code for lambda function"

click here to access [boto3 config client](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/config.html)

<details>![image](uploads/7d74f804371266fc032ad3b331d4d602/image.png)<summary>Click to see the code deployed from this remediation</summary></details>

- **Step 4** – Deploy then test Code. If it gives an AccessDenied, then you have to create an [iam role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) and attach a policy that would allow lambda access config rule. Also attach a second & third policy to the role that would allow lambda make changes in s3 buckets and send notification on SNS.

<details>![image](uploads/a868765ce9a8af2e34f8c7637f3cc55d/image.png)<summary>Click to see remediation policies</summary></details>


- **Step 5** – Once the proper roles has been assigned, your lambda would deploy the function to access config, s3 and make the required remediation.

- **Step 6** – Create an SNS to send email that an unencrypted object was added to your bucket. First create an sns topic and add subscriptions.
