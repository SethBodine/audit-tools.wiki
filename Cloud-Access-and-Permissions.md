# Cloud Access and Permissions

This page covers the minimum permissions required to run security assessments against each supported cloud provider. Follow least-privilege principles — create a dedicated audit account and disable or delete it when the review is complete.

---

## AWS

1. Create a Policy Group named `IAM-Audit-Group`
2. Assign the following managed policies to `IAM-Audit-Group`:

```
arn:aws:iam::aws:policy/ReadOnlyAccess
arn:aws:iam::aws:policy/SecurityAudit
```

3. Create an IAM user and assign it to `IAM-Audit-Group`
4. Create an Access Key for the account for use with the CLI

### Optional - MFA Self-Registration Policy

Create a custom policy named `IAM-Audit-MFASelfManage` to allow the audit user to register their own MFA device. See the [AWS documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_my-sec-creds-self-manage-mfa-only.html) for the full policy JSON.

5. Enable MFA on the account

### Optional - Self-Managed Access Keys Policy

Create a custom policy named `IAM-Audit-ManageOwnAccessKeys` to allow the audit user to manage their own access keys. See the [AWS documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#access-keys_required-permissions) for additional information and [AWS documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-keys_required-permissions.html) for the full policy JSON.


---

## Azure

### Identity

Request an account against the default tenant domain (e.g. `john.doe@abcdorg.onmicrosoft.com`). This limits the account's blast radius and avoids confusion with existing users in the customer's domain.

### Entra ID (M365)

Assign the following roles. Known limitations as of August 2024 are noted below.

```
Security Reader
Global Reader
```

### Azure Subscriptions

```
Reader
Security Reader
```

### Built-in Role Limitations

The limitations below reflect the current state as documented by Microsoft. This list changes as Microsoft updates role support — always check the [official permissions reference](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference) for the latest.

#### Global Reader
* [Teams admin center](https://learn.microsoft.com/en-us/microsoftteams/manage-teams-in-modern-portal) - Global Reader cannot read Teams lifecycle, Analytics & reports, IP phone device management, and App catalog. For more information, see [Use Microsoft Teams administrator roles to manage Teams](https://learn.microsoft.com/en-us/microsoftteams/using-admin-roles).
* [Privileged Access Management](https://learn.microsoft.com/en-us/microsoft-365/compliance/privileged-access-management) doesn't support the Global Reader role.
* [Azure Information Protection](https://learn.microsoft.com/en-us/azure/information-protection/what-is-information-protection) - Global Reader is supported [for central reporting](https://learn.microsoft.com/en-us/azure/information-protection/reports-aip) only, and when your Microsoft Entra organization isn't on the [unified labeling platform](https://learn.microsoft.com/en-us/azure/information-protection/faqs#how-can-i-determine-if-my-tenant-is-on-the-unified-labeling-platform).
* [SharePoint](https://learn.microsoft.com/en-us/sharepoint/get-started-new-admin-center) - Global Reader has read access to SharePoint Online PowerShell cmdlets and Read APIs.
* [Power Platform admin center](https://learn.microsoft.com/en-us/power-platform/admin/admin-documentation) - Global Reader is not yet supported in the Power Platform admin center.
* Microsoft Purview doesn't support the Global Reader role.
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

### Device Codes

As of February 2024, Microsoft recommends disabling Device Code flows via Conditional Access Policies. See the [Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/how-to-policy-authentication-flows) for details.

---

## Google Cloud

1. Create a new account in Google Workspace
2. Assign the Super Admin role to the account
3. Ensure 2FA is configured at first login - this may require a screen share session to scan a QR code

---

## Oracle Cloud

1. Create a new Group named `Audit-Group`
2. Create a Policy statement and assign it to `Audit-Group`:

```
allow group 'Audit-Group' to read all-resources in tenancy
allow group 'Audit-Group' to manage api-keys in tenancy where target.resource.id = request.user.id
```

3. Create an identity (local auth domain or remote SSO) and assign it to `Audit-Group`
4. Log in as the new account, create an API key pair, and store the private key securely

---

## Alibaba Cloud

### Policy-Based Configuration

1. Create a new Group named `Audit-Group`
2. Create a Policy with the following JSON and assign it to `Audit-Group`:

```json
{
    "Version": "1",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "*:Get*",
                "*:Audit*",
                "*:Describe*",
                "*:Query*",
                "*:List*"
            ],
            "Resource": "*"
        }
    ]
}
```

3. Create an identity and assign it to `Audit-Group`

### Role-Based Configuration

TBC - may not be supported by all tools.

> Note: Disable this account immediately when the review is complete. Proceed with caution as there is a risk of unintended changes.
