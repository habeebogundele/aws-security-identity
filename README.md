Assignment: AWS IAM Tasks
Objective 1: Create an IAM User with Restricted Permissions and Test Access
Step 1: Sign in to AWS Console
Go to Amazon Web Services Console
Log in as the root user or administrator account
Step 2: Open IAM Service
Search for IAM
Click IAM Dashboard
Step 3: Create New User
Click Users
Click Create user
Enter username (example: user_1)
Select Provide user access to AWS Management Console
Set password
Step 4: Assign Restricted Permissions

Choose Attach policies directly

Use a limited policy like:

AmazonS3ReadOnlyAccess

This allows viewing S3 buckets but prevents deleting or modifying resources.

Step 5: Create User

Click Create user

Step 6: Test Access
Sign out of admin account
Log in using the new IAM user credentials


Objective 2: Set Up Multi-Factor Authentication (MFA) for IAM User
Step 1:

Login again as Admin.

Step 2:

Go to IAM → Users → Select user_1

Step 3:

Click Security credentials

Step 4:

Under Multi-factor authentication, click Assign MFA device

Step 5:

Choose:

Virtual MFA device (recommended)

Use app:

Google Authenticator

Step 6:
Scan QR code
Enter two generated codes
Click Assign MFA
Expected Result:

User now requires password + OTP code to log in.

Objective 3: Create and Attach a Custom Policy to an IAM Role
Step 1: Create Custom Policy

Go to IAM → Policies → Create Policy

Choose JSON and paste:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    }
  ]
}

This policy only allows viewing Amazon Elastic Compute Cloud instances.

Step 2:

Click Next

Name it:

EC2ReadOnlyCustomPolicy

Create policy.

Step 3: Create IAM Role
Go to IAM → Roles
Click Create role
Choose trusted entity:
AWS service
Use case:
EC2
Step 4:

Attach the custom policy:

EC2ReadOnlyCustomPolicy

Step 5:

Name role:

EC2ViewerRole

Create role.

Expected Result:

Any EC2 instance using this role can only describe/view EC2 instances.