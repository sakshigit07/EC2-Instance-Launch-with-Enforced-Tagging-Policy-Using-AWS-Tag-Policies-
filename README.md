## Title: EC2 Instance Launch with Enforced Tagging Policy Using AWS Tag Policies

### Scenario:

As part of standardization and cost management practices, your organization
requires every EC2 instance to be launched with specific tags for identification and
accountability. The AWS environment has a tag policy in place that prevents
launching EC2 instances unless the required tags are provided.

### Objective:

Create a hands-on project where the intern:

- Understands and applies tagging best practices in AWS.
- Configures and verifies the tag policy enforcement.
- Launches EC2 instances through the AWS Console or CLI only when
mandatory tags are provided.
- Demonstrates how the absence of tags prevents instance creation.


### Description of tag policy:

The tag enforcement policy uses an IAM policy attached to a user or a role while launching instances. This checks whether the tags are provided during launching instance. If a user launches instances without tags, policy triggers and instance creation stops. 

To launch instance successfully, this policy require four tags :

1. Name: To identify the user.
2. emailID: Stores the user’s email address
3. phoneNo. : Used to store the user’s phone number.
4. Place: To store the location of user.

#### Screenshot of instance launch success with tags

![alt text](images/Screenshot(304).png)

#### Screenshot of instance launch failure without tags

![alt text](images/Screenshot(302).png)

# A step-by-step guide:

### 1. How to enforce tag policy

- Navigate the IAM policies console :
    - Create policy
    - Switch to JSON and paste this.
    
    ```bash
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "EnforceMandatoryEC2Tags",
                "Effect": "Deny",
                "Action": "ec2:RunInstances",
                "Resource": [
                    "arn:aws:ec2:*:*:instance/*",
                    "arn:aws:ec2:*:*:volume/*"
                ],
                "Condition": {
                    "Null": {
                        "aws:RequestTag/Name": "true",
                        "aws:RequestTag/emailID": "true",
                        "aws:RequestTag/phoneNo": "true",
                        "aws:RequestTag/Place": "true"
                    }
                }
            }
        ]
    }
    ```
    
    - Click next and enter policy name as **`EC2-Tag-Enforcement-Policy` .**
    - Create policy.

### 2. How to apply tags while launching EC2

- Open EC2 console and click on launch instance.
- In **Name and Tags** section,
- Enter name server as `Test server`.
- In add additional tags, enter key-value given below

| Key | value |
| --- | --- |
| Name | sakshi |
| emailID | sakshiyesare1717@gmail.com |
| phoneNo | 9765386208 |
| Place | Pune |

*(Enter the keys carefully, because they are case-sensitive.)*

- Configure AMI, Instance type, key-pair, VPC and **Launch instance**.