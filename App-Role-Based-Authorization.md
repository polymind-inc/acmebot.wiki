# App Role-Based Authorization

Acmebot can require Microsoft Entra app roles before allowing certificate operations. This is useful when you want to restrict who can issue, renew, or revoke certificates from the dashboard or API.

App role checks apply when callers authenticate through App Service Authentication and Microsoft Entra ID.

## Enable app role enforcement

Set the following application setting on the Function App:

- `Acmebot__AppRoleRequired` = `true`

## Create app roles in the generated application registration

Create the following roles on the Microsoft Entra application that was created for App Service Authentication:

- `Acmebot.IssueCertificate`
  - Allows issuing new certificates and renewing existing certificates
- `Acmebot.RevokeCertificate`
  - Allows revoking certificates

Reference:

- [Declare roles for an application - Add app roles and get them from a token - Microsoft Entra | Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps#declare-roles-for-an-application)

![Create app roles](https://user-images.githubusercontent.com/1356444/118352374-17937f00-b59c-11eb-8fb2-850593544a58.png)

## Assign roles to users or groups

Assign the required app role to each user or group that should be allowed to operate Acmebot.

Reference:

- [Assign users and groups to roles - Add app roles and get them from a token - Microsoft Entra | Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps#assign-users-and-groups-to-roles)

![Assign users and groups](https://user-images.githubusercontent.com/1356444/118352406-40b40f80-b59c-11eb-9729-4a3d705633dc.png)

## Result

After app role enforcement is enabled, callers must present a token that contains the appropriate app role before Acmebot allows the requested operation.

## Verify the configuration

After assigning roles, confirm that:

- A user or application with `Acmebot.IssueCertificate` can issue and renew certificates.
- A user or application with `Acmebot.RevokeCertificate` can revoke certificates.
- A caller without the required app role is denied access.
