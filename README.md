# entra-id-rbac-lab

Azure Entra ID lab to practice typical IAM workflows.

## Phase 1: Environment & Identity Setup

- **Resource Provisioning:** Created an Azure resource group and a test storage account to serve as target resources for access control testing.

  ![Resource group creation](images/rg-creation.png)

- **Identity & Group Setup:** Created a Microsoft Entra ID security group and a test user account, then added the user to the group.

  ![Test user and security group creation](images/test-user-creation.png)

- **RBAC Assignment:** Assigned the standard **Reader** RBAC role to the security group at the resource group level to enforce least-privilege access while keeping permissions scalable as the environment grows.

  ![RBAC assignment](images/reader-rbac-role-assignment.png)

- **MFA & Validation:** Enabled a **Temporary Access Pass (TAP)** to satisfy MFA requirements and sign in without registering a phone or authenticator app. Verified least-privilege enforcement by attempting to create a new storage account/resource—the action was blocked as expected, leaving the user with read-only visibility.

  ![Least privilege verification](images/least-privilege-verification.jpeg)

- **Cleanup:** Deleted the test storage account, resource group, and lab identities after validation to avoid unnecessary Azure spend and keep the tenant tidy.
