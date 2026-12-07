
# Conditional Access Policy

## 1. Overview

This document describes the Microsoft Entra Conditional Access policy used alongside the Intune App Protection Policy (APP) to protect organisational data accessed from personally owned iOS and Android devices.

The policy requires an applicable Intune App Protection Policy before users can access the resources covered by the Conditional Access policy.

The objective is to enforce application-level data protection without requiring full device enrolment into Intune.

## 2. Policy configuration

| Setting | Configured value |
|---|---|
| Policy technology | Microsoft Entra Conditional Access |
| User assignment | All users |
| Device platforms | iOS and Android |
| Grant control | Require app protection policy |
| Approved client app requirement | Not configured, based on recalled settings |
| Policy state | Not recalled |
| Target resources | Not recalled |
| User and group exclusions | Not recalled |

**Important:** All users refers to the user assignment. It does not confirm that all cloud applications or resources were selected as the target resources.

## 3. Access control behaviour

The policy uses the **Require app protection policy** grant control.

When a user attempts to access a resource covered by the policy from a supported mobile application:

1. Microsoft Entra evaluates the user's sign-in against the Conditional Access policy
2. The device platform and other configured conditions are evaluated
3. The application must satisfy the app protection policy requirement
4. Access is granted when the applicable Conditional Access requirements are satisfied
5. Access is denied when the required app protection policy control is not satisfied

This allows organisational data to be protected at application level without requiring the personal device to be fully enrolled in Intune.

## 4. Relationship with Intune App Protection Policies

Conditional Access and Intune APP serve complementary purposes.

| Component | Responsibility |
|---|---|
| Microsoft Entra Conditional Access | Controls whether access to protected resources is permitted |
| Intune App Protection Policy | Enforces application-level data protection settings |
| Entra ID user assignment | Determines which users are in scope |
| Microsoft Authenticator / Company Portal | Provides the broker functionality required for device registration |

The Conditional Access policy does not independently configure data transfer restrictions, PIN requirements, encryption or selective wipe. Those controls are configured through Intune App Protection Policies.

## 5. Platform considerations

The policy targets both iOS and Android.

Important implementation considerations:

- App Protection Policy enforcement depends on the application supporting Intune APP
- Devices must register with Microsoft Entra ID for the app protection policy grant control
- A broker application is required: Microsoft Authenticator on iOS, or Microsoft Authenticator or Company Portal on Android
- Application support and behaviour should be validated separately on each platform
- Unsupported applications may fail to satisfy the required grant control

## 6. Security considerations

### Broad user assignment

The policy was configured for all users rather than being restricted to the dedicated `All MAM Users` group.

This creates a broader scope than a MAM-specific deployment. Before reproducing this configuration in a production tenant, assess the impact on users, applications and access scenarios outside the intended BYOD population.

### Emergency access exclusions

Emergency access accounts should be excluded where appropriate to reduce the risk of administrative lockout.

The original exclusion configuration has not been recalled and therefore requires verification.

### Policy validation

The policy should be evaluated using Conditional Access report-only mode and the What If tool before enforcement.

Sign-in logs should be reviewed to confirm:

- Whether the policy was applied
- Whether the device platform condition matched
- Whether the app protection policy grant control was satisfied
- Whether another Conditional Access policy affected the sign-in outcome

## 7. Testing and validation

| Test | Expected result |
|---|---|
| Supported iOS application with applicable APP | Access permitted when all policy requirements are met |
| Supported Android application with applicable APP | Access permitted when all policy requirements are met |
| Application without applicable APP | Access denied where the policy applies |
| User accessing a resource outside the policy scope | Behaviour depends on other applicable Conditional Access policies |
| Unsupported mobile application | May fail to satisfy the APP grant control |
| Emergency access account | Behaviour depends on the configured exclusions |

**Validation status:** Historical configuration documented from recollection. Independent reproduction and testing in a personal tenant have not yet been completed.

## 8. Known limitations

- Conditional Access does not guarantee that every mobile application supports APP
- Device platform conditions rely on information supplied by the device and should not be treated as a standalone security boundary
- The policy does not replace application-level data protection controls
- Other Conditional Access policies may also influence the final access decision
- The original target resource scope, policy state and exclusions require confirmation

## 9. References

- [Microsoft Learn: Require approved client apps or app protection policy](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-policy-approved-app-or-app-protection)
- [Microsoft Learn: Conditional Access grant controls](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant)
- [Microsoft Learn: Conditional Access conditions](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-conditions)

## 10. Project status

The policy's principal configuration has been documented from previous implementation experience.

The original tenant configuration is not currently available for independent verification. Unrecalled settings have been identified rather than assumed.
