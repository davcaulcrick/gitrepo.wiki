**Documentation Overview GROUP 1** 

Problem Statement : I am starting an exchange company and I want to get the rate at which exchange rate fluctuates. I want to get the exchange rate as a JSON output every hour

Problem Identification (Because this is a puesdo/test scenario we have to look into console and create an S3 bucket with a folder called output; develop a python code to get exchange rates, deploy it on an EC2 instance, and copy it over to the s3 bucket

- **Step 1** – log into your [AWS console](https://aws.amazon.com/console/)

- **Step 2** – Create an S3 bucket (GRP 1 created 1 bucekt). To create an s3 bucket, search for s3, open it and click on create bucket, then put in your specifications for the bucket. If this is your first time creating buckets, check this [s3 bucket documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html) on how to create it.

**Remediation** 
This project was done with an EC2 instance, Cron Job, S3 bucket, python and an automation script to keep the process running in a sequence we want it to. 
The remediation of the project was done with a python script being deployed on an EC2 instance, then a cron job was put in place to run the python script and an automation script every hour to write these JSON files into a bucket. 
- **Step 1** – Create an AWS [EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) for deployment.

- **Step 2** – Create a policy for EC2 to have access to an S3 bucekt (We then did an SSH into the EC2 instance `ssh -i ec2-54-226-84-97.compute-1.amazonaws.com`). Once you are in, you create a virtual environment using the command `python3 -m venv venv` after executing this command, activate the virtual environment with the command `source venv/bin/activate` This activates your virtual environment
<details>![image](uploads/692a58014b07ab0c16f23c70c362d526/image.png)</details>

- **Step 3 ** - install the various python package libraries needed for the project to run in the EC2 instance. 
`pip install pandas` `pip install boto3 ` `pip install json ` `pip install requests `. Also create two folders called Script (this is where your code would be) and Output (The output of your code)

- **Step 4 ** - The S3 Bucket is needed to be accessed in the EC2 instance. In order to make this work, install an AWSCLI in your instance `pip install awscli` to list your buckets type in `aws s3 ls` [AWS CLI](https://docs.aws.amazon.com/cli/latest/reference/s3/)


- **Step 5** – Now create a new python script that would take in various exchange rates of the world's currency and output it. provide a name for this script. and upload it to the EC2 instance. You can also alternatively code in the instance. But first, you create a file in the script folder directory of your venv `touch exchange_currency.py` write your code in there. 
 <details>![image](uploads/84befcd59dd3d1dcfe4654330bc0eee1/image.png).<summary>Click to view creation page</summary></details>


> For you to start your code in python, you have to import boto3 client library and Json library.
>>`import boto3`
>>>`import json`
>>>> " Write your code for python code function here"


<details>![image](uploads/7d74f804371266fc032ad3b331d4d602/image.png)<summary>Click to see the code deployed from this remediation</summary></details>

- **Step 4** – Deploy then test Code. If it gives an AccessDenied, then you have to create an [IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) and attach a policy that would allow EC2 access S3 bucket rule. Also attach a second & third policy to the role that would allow EC2 make changes and send notification on SNS.

<details>![image](uploads/a868765ce9a8af2e34f8c7637f3cc55d/image.png)<summary>Click to see remediation policies</summary></details>

- **Step 5** – Create an automation script which is a .sh file. Do a linux command to get that created `touch automation.sh`. Create a copy script into it `aws s3 cp /home/ec2-user/venv/output/ s3://awsbucket33 --recursive`. Once that is done. 

- **Step 6** - Create a CRON JOB to automate the scripts from running every hour. Use [CRONJOB](https://crontab.guru/#*_*_*_*) for your detailed understanding of CRON. for the script we add a cron job to run every hour. We do the same also for the automation script. 
To open a cron Job use command `crontab -e` which displays the edit for your cron job. Use `crontab -l` to display your cron jobs.

<details>![image](uploads/a868765ce9a8af2e34f8c7637f3cc55d/image.png)<summary>Click to see remediation policies</summary></details>

To get the directory of python type `which python`
To get the directory of python type `which bash`
The cron tab keeps running 


- **Step 7** – Once the proper roles has been assigned, your EC2 would deploy the function to s3, and make the required remediation.

- **Step 8** – Create an SNS to send email that an object was added to your bucket. First create an sns topic and add subscriptions. 
click here to access [boto3 config client](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/config.html)


