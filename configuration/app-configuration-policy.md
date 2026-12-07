
# Microsoft Intune App Configuration Policies

## 1. Overview

This document describes the application configuration used alongside Microsoft Intune App Protection Policies to support secure access to Microsoft 365 applications on personally owned iOS and Android devices.

The configuration targets four Microsoft applications:

- Microsoft Outlook
- Microsoft Teams
- Microsoft OneDrive
- Microsoft Edge

The objective is to provide a consistent application experience across both mobile platforms while maintaining organisational data protection requirements.

## 2. Application scope

| Application | Platform | Management approach |
|---|---|---|
| Microsoft Outlook | iOS and Android | App configuration and APP |
| Microsoft Teams | iOS and Android | App configuration and APP |
| Microsoft OneDrive | iOS and Android | App configuration and APP |
| Microsoft Edge | iOS and Android | App configuration and APP |

The applications are targeted within the MAM solution scope.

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

## 6. Cross-platform considerations

The configuration targets both iOS and Android.

Although the intended application experience is consistent, individual configuration settings and their behaviour may differ between operating systems.

Platform-specific functionality should therefore be validated independently.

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

## 8. Project status

The application scope and intended configuration are documented based on the original implementation.

Independent reproduction and platform-specific validation remain outstanding.
