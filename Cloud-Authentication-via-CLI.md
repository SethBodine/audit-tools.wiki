# Authentication Commands via CLI
## AWS
### [Credentials and Configuration files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) 
Paths of configuration files differ within OS, and will only be located once these files are created manually or automatically via aws configure
#### *nux
`~/.aws`
#### Windows
`%USERPROFILE%\.aws\`
#### Files
File Names    | Use
------------- | :-------------
config        | Region and Output format
credentials   | Update [default] as required - this may require 3 entries AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, and AWS_SESSION_TOKEN
### With MFA
The AWS Account needs to be set-up with Access Key and Secret Key, if MFA is configured, it will be configured with a Virtual MFA Device. This ARN can be found in your IAM Account.
```
aws configure                             # May not be required
aws sts get-session-token --serial-number arn:aws:iam::[accountnumber]:mfa/[username] --token-code code-from-token [6 Digit Code]
aws configure                             # Update Secret and Key
aws configure set aws_session_token [SESSION_TOKEN_HERE] # Add temporary Session Token
aws iam generate-credential-report        # Generates IAM Credential Report
```
### Without MFA
This approach is not advised
```
aws configure                             # Update Secret and Key
aws iam generate-credential-report        # Generates IAM Credential Report
```
***
### IAM Roles (Assume a Role against one or more AWS Accounts)
In the event that a Role vs Policies are required, ensure the following is known:
1. Role Name
2. AWS Account IDs
```
aws sts assume-role --role-arn "arn:aws:iam::[AWS Account]:role/[IAM Role Name]" --role-session-name AWSCLI-Session
```
## Azure
### Modern Authentication Web Portal
If your client supports Modern Auth and can instigate a browser session this is the ideal approach
```
az login
```
### Modern Authentication Web URL
If your client does not support, or fails to launch a browser session, you may be asked to navigate to a URL and provide a Code to Authenticate
```
az login --use-device-code
```
## GCP
### Login without GUI (via Browser)
```
gcloud auth login --no-launch-browser
gcloud project list
gcloud config set project [PROJECT_ID]
```