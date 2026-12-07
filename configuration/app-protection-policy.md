
# Microsoft Intune App Protection Policy

## 1. Overview

This document describes the Microsoft Intune App Protection Policy (APP) implemented to protect organisational data accessed through personally owned iOS and Android devices.

The solution uses Mobile Application Management without requiring full device enrolment (MAM-WE).

The policy provides application-level data protection, authentication controls, encryption and conditional launch security.

## 2. Policy scope

| Attribute | Configuration |
|---|---|
| Management type | MAM without enrolment |
| Device ownership | BYOD |
| Target group | All MAM Users |
| Platforms | iOS/iPadOS and Android |
| Policy type | App Protection Policy |

## 3. Data protection configuration

### 3.1 Application data transfer

| Setting | Configured value | Purpose |
|---|---|---|
| Send organisational data to other apps | Policy managed apps | Restricts corporate data transfers to policy-managed applications |
| Receive data from other apps | Policy managed apps | Restricts incoming data transfers to policy-managed applications |
| Save copies of organisational data | Block | Prevents saving corporate data through supported application save/export functions |
| Restrict cut, copy and paste between apps | Policy managed apps | Restricts clipboard transfers to applications governed by applicable APP policies |

These controls establish boundaries around corporate information and reduce the risk of accidental data leakage into unmanaged applications.

### 3.2 Application authentication

| Setting | Configured value | Purpose |
|---|---|---|
| Require PIN for access | Enabled | Requires application-level PIN authentication |
| Require biometric authentication | Enabled | Allows biometric authentication as an alternative to the application PIN |

Biometric authentication provides a convenient authentication method while retaining the PIN as a fallback, subject to platform and policy behaviour.

### 3.3 Data encryption

| Setting | Configured value | Purpose |
|---|---|---|
| Encrypt organisational data | Require | Enforces encryption of organisational data within supported policy-managed applications |

Encryption helps protect corporate information stored by supported applications.

## 4. Conditional launch configuration

Conditional launch controls enforce security requirements based on device conditions.

| Condition | Action | Purpose |
|---|---|---|
| Device detected as compromised | Wipe organisational data | Removes corporate application data when the configured compromised-device condition is triggered |

The wipe action is intended to protect organisational information when a device is detected as compromised.

The exact platform-specific thresholds and execution behaviour should be validated.

## 5. Selective wipe

Microsoft Intune selective wipe provides administrators with the ability to remove organisational data from supported policy-managed applications without intentionally removing personal information.

Potential use cases include:

- Employee departure
- Lost or stolen personal devices
- Withdrawal of corporate access
- Security incidents

Selective wipe is an administrative capability and is separate from the conditional launch wipe action configured for compromised devices.

## 6. Security design

The implementation uses layered application-level protection:

- Restricted data transfer between applications
- Controlled clipboard operations
- Prevention of saving corporate data through supported application functions
- Application-level PIN authentication
- Biometric authentication
- Required encryption of organisational data
- Conditional launch protection against compromised devices
- Selective removal of corporate information

These controls operate alongside Microsoft Entra Conditional Access, which requires an app protection policy for applicable access scenarios.

## 7. Validation requirements

| Test | Expected result |
|---|---|
| Transfer corporate data to unmanaged application | Restricted |
| Transfer corporate data between policy-managed applications | Permitted, subject to other restrictions |
| Copy and paste corporate information into unmanaged applications | Restricted |
| Save corporate data to prohibited locations | Blocked |
| Access protected application without required authentication | Denied |
| Authenticate using configured biometric method | Permitted |
| Access from compromised device | Configured wipe action triggered |
| Administrative selective wipe | Corporate application data removed |
| Access corporate resources through approved applications | Permitted, subject to Conditional Access |

## 8. Technical considerations

- APP controls apply within supported applications rather than providing device-wide management
- iOS and Android may have different implementation behaviours
- Clipboard and data transfer restrictions depend on the destination application's management status
- Conditional launch wipe behaviour must be tested on each supported platform
- Selective wipe should be distinguished from device factory reset
- Conditional Access and APP assignments must remain aligned

## 9. Project status

Configuration details are documented based on the original implementation.

Independent reproduction and validation of all policy behaviours remain outstanding.
