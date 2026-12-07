
# Microsoft Intune App Protection Policy

## 1. Overview

This document describes the application protection controls implemented using Microsoft Intune to secure organisational data on personally owned iOS and Android devices.

The policy is designed to protect corporate information at application level without requiring full device enrolment.

The configuration focuses on data loss prevention, application access security, encryption and corporate data removal.

## 2. Policy scope

| Attribute | Configuration |
|---|---|
| Management type | Mobile Application Management (MAM) |
| Device ownership | Personally owned (BYOD) |
| Device enrolment | Not required |
| Target group | All MAM Users |
| Platforms | iOS/iPadOS and Android |
| Policy type | App Protection Policy |

Note: Platform-specific policy assignments and settings should be documented separately where they differ.

## 3. Data protection settings

### 3.1 Application data transfer

| Setting | Configured value | Security purpose |
|---|---|---|
| Send organisational data to other apps | Policy managed apps | Restricts outgoing corporate data transfers to other policy-managed applications |
| Receive data from other apps | Policy managed apps | Restricts incoming data transfers to policy-managed applications |
| Save copies of organisational data | Block | Prevents users from saving corporate data through supported application save/export functions |
| Restrict cut, copy and paste between apps | Configured | Limits clipboard transfers between managed and unmanaged applications |

These controls reduce the risk of corporate information being transferred into unmanaged applications or personal storage locations.

### 3.2 Application authentication

| Setting | Configured value | Security purpose |
|---|---|---|
| Require PIN for access | Enabled | Requires an application-level PIN to access organisational data |
| Require biometric authentication | Enabled | Enables biometric authentication as an additional or alternative access mechanism, depending on policy configuration |

Application-level authentication provides an additional security boundary independently of the device lock screen.

### 3.3 Encryption

| Setting | Configured value | Security purpose |
|---|---|---|
| Encrypt organisational data | Enabled | Protects organisational data within supported policy-managed applications |

Encryption helps protect corporate information stored by supported applications.

### 3.4 Conditional launch

| Setting | Configured value | Security purpose |
|---|---|---|
| Block access when device is compromised | Enabled | Prevents access through policy-managed applications when the configured compromised-device condition is detected |

This control provides additional protection against potentially compromised devices.

The exact conditional launch threshold and action should be recorded separately.

## 4. Corporate data removal

### Selective wipe

Intune selective wipe provides the ability to remove organisational data from policy-managed applications without requiring removal of personal information or the entire application.

Potential use cases include:

- Employee departure
- Loss or theft of a personal device
- Withdrawal of corporate access
- Security incidents requiring corporate data removal

Selective wipe is an administrative capability rather than a standalone APP toggle.

## 5. Security design considerations

The policy uses multiple layers of protection:

- Application-level authentication
- Encryption of organisational data
- Restrictions on cross-application data transfers
- Restrictions on saving corporate information
- Protection against access from compromised devices
- Remote removal of organisational application data

These controls work alongside Microsoft Entra ID Conditional Access to enforce application protection requirements when accessing corporate resources.

## 6. Validation requirements

The following behaviours should be tested and documented:

| Test | Expected result |
|---|---|
| Transfer corporate data to unmanaged application | Restricted |
| Transfer data between policy-managed applications | Permitted, subject to other restrictions |
| Save corporate data to prohibited locations | Blocked |
| Access protected application without required PIN | Denied |
| Use configured biometric authentication | Permitted |
| Access from compromised device | Blocked when configured condition is met |
| Selective wipe | Corporate application data removed |
| Access corporate data through an approved managed application | Permitted, subject to applicable access policies |

## 7. Limitations and considerations

- APP controls operate within supported applications rather than providing complete device-wide management
- Behaviour can differ between iOS/iPadOS and Android
- Some operating system features and application integrations have platform-specific limitations
- Selective wipe does not guarantee removal of data previously transferred to unmanaged external locations
- Conditional Access and APP assignments must be configured consistently

## 8. References

- Microsoft Intune App Protection Policies
- Microsoft Intune Data Protection Framework
- Microsoft Intune iOS/iPadOS App Protection Policy Settings
- Microsoft Intune Android App Protection Policy Settings
