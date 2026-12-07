# Evidence Register

## 1. Purpose

This document provides an inventory of the evidence supporting the Microsoft Intune Mobile Application Management (MAM) implementation.

The register identifies the available configuration screenshots, architectural diagrams and historical test evidence contained in the original MAM Solution Design document.

Evidence is categorised according to what it demonstrates:

- Architecture and solution design
- Intune policy configuration
- Microsoft Entra Conditional Access
- Application behaviour
- Functional and security testing
- Administrative offboarding

The original source document is the primary reference for the historical implementation evidence.

## 2. Source document

| Attribute | Details |
|---|---|
| Source document | MAM Solution Design |
| Document format | Microsoft Word |
| Total pages | 11 |
| Evidence type | Configuration screenshots, architecture diagrams and test results |
| Evidence status | Historical implementation evidence |
| Independent reproduction | Not yet completed |

## 3. Architecture and design evidence

| Evidence ID | Description | Source page | Evidence type | What it demonstrates |
|---|---|---:|---|---|
| EV-001 | Proposed MAM solution architecture diagram | 2 | Architecture diagram | Overall MAM workflow, identity assignment, Conditional Access, APP enforcement and selective wipe |
| EV-002 | Business requirements and proposed solution mapping | 1 | Design documentation | Mapping of business requirements to Intune and Entra security controls |
| EV-003 | Microsoft 365 licensing and test-user configuration | 3 | Configuration screenshot and documentation | Original test environment, licensing approach and test-user allocation |

## 4. Intune App Protection Policy evidence

| Evidence ID | Description | Source page | Evidence type | What it demonstrates |
|---|---|---:|---|---|
| EV-004 | Intune App Protection Policy overview | 3 | Configuration screenshot | Separate iOS and Android App Protection Policies |
| EV-005 | Android data protection configuration | 4 | Configuration screenshot | Android application-level data protection settings |
| EV-006 | iOS data protection configuration | 4–5 | Configuration screenshot | iOS application-level data protection settings |
| EV-007 | Managed application targeting | 5 | Configuration screenshot | Targeting of core Microsoft 365 applications |

The original design document annotates the data protection settings against the business requirements, including:

- Restricting corporate data movement into unmanaged applications
- Preventing unrestricted local document storage
- Restricting data transfer to permitted managed applications
- Controlling the use of unmanaged browsers
- Limiting exposure of corporate data outside managed applications

## 5. Device enrolment restriction evidence

| Evidence ID | Description | Source page | Evidence type | What it demonstrates |
|---|---|---:|---|---|
| EV-008 | Android device platform restriction | 6 | Configuration screenshot | Android personal device enrolment restriction |
| EV-009 | iOS device platform restriction | 6 | Configuration screenshot | iOS personal device enrolment restriction |

**Configuration context:**

The original implementation used Device Platform Restrictions to prevent device enrolment as part of the MAM-only architecture.

The confirmed implementation scope was to block all device enrolment on both iOS and Android, regardless of ownership.

The screenshots should be treated as historical configuration evidence, not independent proof that every enrolment attempt was tested.

## 6. Application access requirements evidence

| Evidence ID | Description | Source page | Evidence type | What it demonstrates |
|---|---|---:|---|---|
| EV-010 | iOS App Protection access requirements | 6 | Configuration screenshot | Application PIN, biometric and inactivity requirements |
| EV-011 | Android App Protection access requirements | 6 | Configuration screenshot | Application PIN, biometric and inactivity requirements |
| EV-012 | iOS conditional launch settings | 7 | Configuration screenshot | Conditional launch controls for device and application security conditions |
| EV-013 | Android conditional launch settings | 7 | Configuration screenshot | Conditional launch controls for device and application security conditions |

The original conditional launch configuration includes controls relating to:

- Maximum PIN attempts
- Offline access periods
- Jailbroken or rooted devices
- Minimum operating system versions
- Device security conditions

The exact settings should be interpreted from the original screenshots and the corresponding policy documentation.

## 7. Conditional Access and application assignment evidence

| Evidence ID | Description | Source page | Evidence type | What it demonstrates |
|---|---|---:|---|---|
| EV-014 | App Protection Policy group assignment | 7 | Configuration screenshot | Assignment to the `All MAM Users` dynamic group |
| EV-015 | App Configuration Policy assignment | 7 | Configuration screenshot | Application configuration policy assignment |
| EV-016 | Microsoft Entra Conditional Access policy | 7 | Configuration screenshot | Historical Conditional Access configuration used alongside APP |

The confirmed Conditional Access configuration documented separately in this repository includes:

- User assignment: All users
- Target resources: All resources
- Platforms: iOS and Android
- Grant control: Require app protection policy
- Dedicated break-glass administrator account excluded

The original screenshot should not be treated as proof of every setting now documented unless the relevant values are legible and visible.

## 8. Functional test execution evidence

The original document records nine functional tests on pages 8–10.

| Evidence ID | Test reference | Description | Source page | Recorded result |
|---|---|---|---:|---|
| EV-017 | TR-01 | Copy text from Outlook into personal Notes | 8 | Pass |
| EV-018 | TR-02 | Require application PIN | 8 | Pass |
| EV-019 | TR-03 | Restrict saving corporate documents to local storage | 8 | Pass, with qualification |
| EV-020 | TR-04 | Copy text from Outlook into Teams | 8–9 | Pass |
| EV-021 | TR-05 | Require MFA registration | 9 | Pass |
| EV-022 | TR-06 | Synchronise Outlook contacts to native contacts | 9 | Pass |
| EV-023 | TR-07 | Restrict corporate calendar configuration in native calendar | 9 | Pass |
| EV-024 | TR-08 | Enforce Microsoft Edge for organisational web links | 10 | Pass |
| EV-025 | TR-09 | Perform administrative App selective wipe | 10 | Pass |

### Evidence qualifications

**EV-019: Local document storage**

The original test demonstrated that OneDrive was available as a save destination and unrestricted local storage was prevented.

SharePoint was not installed on the test device, so SharePoint behaviour was not independently verified.

**EV-022: Outlook contacts**

The test demonstrated that Outlook contacts could synchronise to the native contacts application.

This confirms the intended functionality but also illustrates the exposure of corporate contact information outside the managed application boundary.

**EV-025: Selective wipe**

The original evidence shows the administrative wipe request and the user-facing notification that organisational data had been removed.

This demonstrates application-level selective wipe, not a full device wipe.

## 9. Evidence availability and outstanding work

| Evidence area | Historical evidence | Outstanding work |
|---|---|---|
| Architecture | Available | Recreate diagram in a clean, publishable format |
| APP configuration | Available | Independently reproduce and validate |
| Device enrolment restrictions | Available | Independently reproduce and test enrolment attempts |
| Access requirements | Available | Validate separately on iOS and Android |
| Conditional Access | Available | Verify all policy settings against a current configuration |
| App configuration | Available | Validate contacts and calendar behaviour |
| Functional testing | Available | Repeat tests and record platform-specific results |
| Selective wipe | Available | Independently reproduce and validate |

## 10. Evidence handling and sanitisation

Before publishing evidence to GitHub, review every screenshot and document for sensitive information.

Remove or obscure:

- Real user names and email addresses
- Tenant IDs and organisation identifiers
- Company names and branding where confidential
- Personal contact information
- Internal URLs and domain names
- Authentication tokens, credentials and secrets
- Any information belonging to the original employer or client

Use fictional test identities and a personal lab tenant for independently reproduced evidence.

Do not publish original employer screenshots unless you have permission to do so.

## 11. Project evidence status

| Category | Status |
|---|---|
| Historical architecture evidence | Available |
| Historical policy configuration evidence | Available |
| Historical functional test evidence | Available |
| Historical test results | 9 passed |
| Evidence register | Documented |
| Sanitised GitHub evidence files | Not yet added |
| Independent lab evidence | Outstanding |

## 12. Conclusion

The original MAM Solution Design document provides evidence of the architecture, policy configuration and functional testing undertaken during the implementation.

The evidence supports the documented historical implementation, while the outstanding validation activities identify areas that should be reproduced in an independent lab environment.

This register provides traceability between the solution design, configuration documentation, test plan and historical test results.
