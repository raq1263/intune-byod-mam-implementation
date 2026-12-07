
# Solution architecture

## 1. Overview

This solution implements Microsoft Intune Mobile Application Management (MAM) to protect corporate data accessed through personally owned iOS and Android devices.

The architecture uses Microsoft Entra ID Conditional Access alongside Intune App Protection Policies (APP) to enforce application-level security without requiring full device enrolment.

## 2. Architecture components

| Component | Responsibility |
|---|---|
| Microsoft Entra ID | Identity management and authentication |
| Dynamic security group | Targeting users within the MAM scope |
| Microsoft Intune | Application management and policy deployment |
| App Protection Policies | Corporate data protection within supported applications |
| App Configuration Policies | Application configuration |
| Conditional Access | Enforcing application protection requirements |
| Microsoft 365 | Corporate resources being accessed |

## 3. Identity and group management

A dedicated dynamic security group named `All MAM Users` is used to target users requiring application-level protection.

This allows policies to be assigned centrally without manually maintaining individual user assignments.

## 4. Application Protection Policies

Microsoft Intune App Protection Policies are assigned to the relevant user group.

These policies enforce application-level data protection controls, including:

- Restricting data transfer between managed and unmanaged applications
- Controlling access to corporate data
- Requiring application PIN or biometric authentication
- Protecting corporate information within supported applications
- Enabling selective removal of corporate application data

## 5. Conditional Access integration

Microsoft Entra Conditional Access is configured to require an app protection policy for applicable access scenarios.

This ensures that users accessing protected corporate resources through supported mobile applications must satisfy the configured application protection requirements.

The Conditional Access policy works alongside Intune App Protection Policies rather than replacing them.

## 6. Application configuration

Intune App Configuration Policies are used to configure supported managed applications.

Microsoft Outlook is included in the application configuration scope.

## 7. Device enrolment restrictions

Device enrolment restrictions are configured separately to prevent unauthorised personal device enrolment where required by the organisation.

This supports the BYOD model by separating application-level management from full device management.

## 8. Security boundaries

The solution aims to maintain separation between personal and corporate information.

Intune MAM protects organisational data within supported applications without providing the same device-wide management capabilities as full MDM enrolment.

## 9. Design considerations

- Conditional Access and App Protection Policies must have compatible assignments
- Policies must target the intended users and supported applications
- Exclusions and emergency access accounts must be considered
- Application protection requirements must be tested on supported platforms
- Device enrolment restrictions must not inadvertently prevent legitimate corporate device enrolment
