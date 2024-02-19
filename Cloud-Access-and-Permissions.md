# Cloud Access and Permissions
## AWS

1. Create a Policy Group `IAM-Audit-Group` 
2. Assign the following Policies to `IAM-Audit-Group` 
```
arn:aws:iam::aws:policy/ReadOnlyAccess
arn:aws:iam::aws:policy/SecurityAudit
```
_Optionally_ Create and assign the [Custom Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_my-sec-creds-self-manage-mfa-only.html) named `IAM-Audit-MFASelfManage` to allow MFA self registration
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowViewAccountInfo",
            "Effect": "Allow",
            "Action": "iam:ListVirtualMFADevices",
            "Resource": "*"
        },
        {
            "Sid": "AllowManageOwnVirtualMFADevice",
            "Effect": "Allow",
            "Action": [
                "iam:CreateVirtualMFADevice",
                "iam:DeleteVirtualMFADevice"
            ],
            "Resource": "arn:aws:iam::*:mfa/${aws:username}"
        },
        {
            "Sid": "AllowManageOwnUserMFA",
            "Effect": "Allow",
            "Action": [
                "iam:DeactivateMFADevice",
                "iam:EnableMFADevice",
                "iam:GetUser",
                "iam:ListMFADevices",
                "iam:ResyncMFADevice"
            ],
            "Resource": "arn:aws:iam::*:user/${aws:username}"
        },
        {
            "Sid": "DenyAllExceptListedIfNoMFA",
            "Effect": "Deny",
            "NotAction": [
                "iam:CreateVirtualMFADevice",
                "iam:EnableMFADevice",
                "iam:GetUser",
                "iam:ListMFADevices",
                "iam:ListVirtualMFADevices",
                "iam:ResyncMFADevice",
                "sts:GetSessionToken"
            ],
            "Resource": "*",
            "Condition": {
                "BoolIfExists": {"aws:MultiFactorAuthPresent": "false"}
            }
        }
    ]
}
```
3. Create IAM identity and assign to Policy Group `IAM-Audit-Group` 
4. create an Access Key for the account for use in the CLI
_Optionally_ Create and assign the [Custom Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#access-keys_required-permissions) named `IAM-Audit-ManageOwnAccessKeys` to allow a user to self manage Access Keys
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CreateOwnAccessKeys",
            "Effect": "Allow",
            "Action": [
                "iam:CreateAccessKey",
                "iam:GetUser",
                "iam:ListAccessKeys",
                "iam:TagUser"
            ],
            "Resource": "arn:aws:iam::*:user/${aws:username}"
        }
    ]
}
```
5. Enable MFA (Either managed during a session with an Admin, or directly if the optional Policy is granted).
***
## Azure
### Identity
The Default (or original tenant is an \[tenantname\].onmicrosoft.com suffixed) domain. 
Requesting an account against this domain, e.g. _john.doe@abcdorg.onmicrosoft.com_ limits the use of this account, and ensures that it is less likely to be confused with a valid User within the customers domain.
### Azure AD (M365)
The following permissions should be assigned, **current limitations as of July 2022** are included below
```
Security Reader
Global Reader
```
### Azure Subscriptions
The following permissions should be assigned, **current limitations as of August 2023** are included below
```
Reader
Security Reader
```
### Built-in Role Limitations
#### Global Reader
[Global Reader](https://docs.microsoft.com/en-us/azure/active-directory/roles/permissions-reference#global-reader) role has a few limitations right now:
* [OneDrive admin center](https://admin.onedrive.com/) - OneDrive admin center does not support the Global Reader role
* [Microsoft 365 admin center](https://admin.microsoft.com/Adminportal/Home#/homepage) - Global Reader can't read integrated apps. You won't find the Integrated apps tab under Settings in the left pane of Microsoft 365 admin center.
* [Office Security & Compliance Center](https://sip.protection.office.com/homepage) - Global Reader can't read SCC audit logs, do content search, or see Secure Score. **Note: This appears to be addressed with the [Security Reader](https://docs.microsoft.com/en-us/azure/active-directory/roles/permissions-reference#security-reader) Role**
* [Teams admin center](https://admin.teams.microsoft.com/) - Global Reader cannot read Teams lifecycle, Analytics & reports, IP phone device management, and App catalog. For more information, see [Use Microsoft Teams administrator roles to manage Teams](https://docs.microsoft.com/en-us/microsoftteams/using-admin-roles).
* [Privileged Access Management (PAM)](https://docs.microsoft.com/en-us/office365/securitycompliance/privileged-access-management-overview) doesn't support the Global Reader role. **Note: This appears to be addressed with the [Security Reader](https://docs.microsoft.com/en-us/azure/active-directory/roles/permissions-reference#security-reader) Role**
* [Azure Information Protection](https://docs.microsoft.com/en-us/azure/information-protection/what-is-information-protection) - Global Reader is supported [for central reporting](https://docs.microsoft.com/en-us/azure/information-protection/reports-aip) only, and when your Azure AD organization isn't on the [unified labeling platform](https://docs.microsoft.com/en-us/azure/information-protection/faqs#how-can-i-determine-if-my-tenant-is-on-the-unified-labeling-platform).
* [SharePoint](https://admin.microsoft.com/sharepoint) - Global Reader currently can't access SharePoint using PowerShell.
* [Power Platform admin center](https://admin.powerplatform.microsoft.com/) - Global Reader is not yet supported in the Power Platform admin center.
#### Reader
The [Reader](https://docs.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#reader) Role grants read resources of all types, except secrets.
### Power Portal/Apps
**Note: It is not recommended that this be included unless extreme care is taken**
- Power Platform Administrator
### Dynamics 365
**Note: It is not recommended that this be included unless extreme care is taken**
- Dynamics 365 Administrator
### SharePoint
**Note: It is not recommended that this be included unless extreme care is taken**
- SharePoint Administrator
***
## Google Cloud
1. Create a new account against the Google Workspace.
2. Assign Super Admin role to the account.
3. Ensure that 2FA is configure at the initial login, this may be require a screen share session to scan a QR Code.

_**Note: Ensure that this account is disabled as soon as the review is complete, and as there is a risk of changes being introduced, proceed with caution**_