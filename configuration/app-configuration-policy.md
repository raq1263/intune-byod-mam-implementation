
# Microsoft Intune App Configuration Policies

## 1. Overview

This document describes the application configuration used alongside Microsoft Intune App Protection Policies to support secure access to Microsoft 365 applications on personally owned iOS and Android devices.

The configuration targets four Microsoft applications:

- Microsoft Outlook
- Microsoft Teams
- Microsoft OneDrive
- Microsoft Edge

The objective is to provide a consistent application experience across both mobile platforms while maintaining organisational data protection requirements.

## 2. Policy configuration

| Setting | Configured value |
|---|---|
| Policy technology | Microsoft Entra Conditional Access |
| User assignment | All users |
| User exclusions | Dedicated break-glass administrator account |
| Target resources | All resources |
| Device platforms | iOS and Android |
| Grant control | Require app protection policy |
| Approved client app requirement | Not configured, based on recalled settings |
| Policy state | Not recalled |

The policy targeted all users and all resources, with the dedicated break-glass administrator account excluded.

The exclusion prevented the emergency administrator account from being subject to the Conditional Access policies that could otherwise restrict emergency access.

## 6. Security considerations

### Broad user and resource assignment

The policy was configured to target all users and all resources, rather than being restricted to the dedicated `All MAM Users` group or selected cloud applications.

This creates a broad enforcement scope. Before reproducing this configuration in a production tenant, assess the impact on users, applications and access scenarios outside the intended BYOD population.

## 3. Outlook configuration

### 3.1 Contacts synchronisation

| Setting | Configuration |
|---|---|
| Save contacts to native contacts application | Enabled |
| Target platforms | iOS and Android |

Contacts synchronisation allows organisational contacts accessed through Outlook to be made available through the native contacts application.

This improves the user experience by allowing users to access relevant contact information outside Outlook.

This configuration must be considered alongside the APP data transfer restrictions to ensure corporate information remains appropriately protected.

### 3.2 Calendar synchronisation

| Setting | Configuration |
|---|---|
| Save calendar events to native calendar application | Disabled |
| Target platforms | iOS and Android |

Native calendar synchronisation was disabled.

Users access their organisational calendar through Outlook rather than synchronising it with the device's native calendar application.

This helps maintain separation between organisational calendar information and personal device applications.

## 4. Application management

The following applications form part of the managed application scope:

### Microsoft Outlook

Primary corporate email, calendar and contacts application.

### Microsoft Teams

Corporate communication, collaboration and meeting application.

### Microsoft OneDrive

Corporate file storage and document access.

### Microsoft Edge

Managed browser for accessing organisational web resources.

## 5. Security considerations

Application configuration works alongside Intune App Protection Policies.

The combined approach provides:

- Consistent application configuration
- Application-level corporate data protection
- Restricted data transfer between managed and unmanaged applications
- Controlled access to corporate information
- Separation of personal and organisational data

## 6. Security considerations

### Broad user and resource assignment

The policy was configured to target all users and all resources, rather than being restricted to the dedicated `All MAM Users` group or selected cloud applications.

This creates a broad enforcement scope. Before reproducing this configuration in a production tenant, assess the impact on users, applications and access scenarios outside the intended BYOD population.

### Break-glass account exclusion

A dedicated administrator account was excluded from the Conditional Access policies, App Protection Policies and other applicable policies.

The account served as the break-glass account, providing an emergency administrative access route if standard access controls prevented administrators from accessing the tenant.

Recommended security considerations for this account include:

- Use a dedicated cloud-only emergency access account
- Protect it with strong authentication appropriate to the organisation's emergency access design
- Keep credentials securely stored and access tightly controlled
- Monitor sign-in activity and generate alerts for its use
- Test emergency access periodically
- Avoid using the account for routine administration

## 7. Validation requirements

| Test | Expected result |
|---|---|
| Access Outlook | Corporate account available |
| Outlook contacts synchronisation | Enabled |
| Outlook calendar synchronisation | Disabled |
| Access Teams | Corporate account available |
| Access OneDrive | Corporate files accessible |
| Access Edge | Managed browsing available |
| Corporate data transfer | Governed by APP restrictions |
| Application protection | Enforced through applicable APP and Conditional Access policies |
