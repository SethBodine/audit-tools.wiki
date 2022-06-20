# Cloud Permissions
## AWS

1. Create a Policy Group `IAM-Aura-Group` 
2. Assign the following Permissions to `IAM-Aura-Group` 
```
arn:aws:iam::aws:policy/ReadOnlyAccess
arn:aws:iam::aws:policy/SecurityAudit
```
3. Create IAM identity and assignto Policy Group `IAM-Aura-Group` 
## Azure
- Assign Global Reader to M365 (Admin) and Azure AD Tenant
- (optional) Global Reader to each Subscription as required
### Power Portal/Apps
- Assign Power Platform administrator
### Dynamics 365
- Assign Dynamics Admin
### SharePoint

## Google Cloud
TBC
# Authentication Commands via CLI
## AWS 

Paths of configuration files 
```
~/.aws/config           # Region and Output format
~/.aws/credentials      # Update [default] as required - this may require 3 entries AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, and AWS_SESSION_TOKEN
```
### With MFA
The AWS Account needs to be set-up with Access Key and Secret Key, if MFA is configured, it will be configured with a Virtual MFA Device. This ARN can be found in your IAM Account.
```
aws configure
aws sts get-session-token --serial-number [arn-of-the-mfa-device] --token-code code-from-token [6 Digit Code]
```
### Without MFA
```
aws configure
```
###

## Azure
### Modern Authentication Web Portal
### Modern Authentication Web URL