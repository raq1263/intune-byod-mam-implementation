# Intune Device Enrolment Restrictions

## 1. Overview

This document describes the Intune enrolment restrictions used as part of the BYOD security solution.

The objective was to prevent personally owned devices from enrolling into Microsoft Intune device management whilst allowing users to access organisational resources through Mobile Application Management (MAM) without enrolment.

This approach separates application-level data protection from full device management.

## 2. Business requirements

- Prevent personally owned devices from enrolling into Intune
- Allow users to access organisational resources through supported managed applications
- Apply application-level data protection without requiring full device enrolment
- Maintain a distinction between personal device management and organisational data protection

## 3. Configuration

| Setting | Configured behaviour |
|---|---|
| Management platform | Microsoft Intune |
| Restriction type | Device enrolment restrictions |
| iOS device enrolment | Blocked |
| Android device enrolment | Blocked |
| Personal device enrolment | Blocked |
| Corporate-owned device enrolment | Blocked |
| MAM without enrolment | Supported through App Protection Policies |

The restriction prevented device enrolment across both supported mobile platforms, irrespective of device ownership.

## 4. Relationship with MAM without enrolment

The solution deliberately separated device enrolment from application-level management.

Although device enrolment was blocked, users could still access organisational resources through supported applications protected by Intune App Protection Policies.

The solution operated as follows:

1. Users were assigned to the `All MAM Users` dynamic Entra ID group
2. Supported applications were configured with Intune App Protection Policies
3. App Configuration Policies provided the required application settings
4. Conditional Access required an applicable App Protection Policy
5. Device enrolment restrictions prevented iOS and Android devices from enrolling into Intune

This allowed organisational data to be protected within supported applications without requiring full device enrolment.

## 5. Security considerations

### Separation of device and application management

MAM without enrolment protects organisational data within supported applications.

It does not provide the same device-level management capabilities as full Intune enrolment.

### User privacy

Preventing personal device enrolment reduces the organisation's management control over employees' personal devices.

Application-level protection provides a more limited management boundary focused on organisational data.

### Enrolment restriction scope

Enrolment restrictions should be reviewed to ensure that blocking personal devices does not unintentionally prevent legitimate corporate-owned device enrolment.

## 6. Testing and validation

| Test | Expected result |
|---|---|
| Attempt to enrol a personally owned iOS device | Enrolment blocked |
| Attempt to enrol a corporate-owned iOS device | Enrolment blocked |
| Attempt to enrol a personally owned Android device | Enrolment blocked |
| Attempt to enrol a corporate-owned Android device | Enrolment blocked |
| Access organisational email through a supported APP-managed application | Access permitted when applicable Conditional Access requirements are met |
| Access organisational data through an unsupported application | Access restricted where Conditional Access applies |

## 7. Known limitations

- MAM without enrolment does not provide full device-level management
- Application-level protection depends on supported applications
- Enrolment restrictions and Conditional Access serve different security purposes
- Exact platform-specific restriction settings require confirmation
