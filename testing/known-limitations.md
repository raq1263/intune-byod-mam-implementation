# Known Limitations and Design Trade-offs

## 1. Overview

This document identifies the known limitations, security considerations and functional compromises associated with the Microsoft Intune Mobile Application Management (MAM) solution.

The solution was designed to provide secure access to Microsoft 365 resources from personally owned iOS and Android devices without requiring full device enrolment into Microsoft Intune.

Although this approach provides application-level data protection, it does not offer the same management capabilities or security coverage as a fully enrolled Mobile Device Management (MDM) solution.

Understanding these limitations is important when assessing whether a MAM-only deployment meets an organisation's security and operational requirements.

## 2. MAM-only architecture limitations

### 2.1 No device-level management

**Limitation:**

The solution does not provide full device-level management because device enrolment is blocked for both iOS and Android, regardless of ownership.

**Impact:**

- No deployment of device-level configuration profiles
- No device-level enforcement of organisational settings
- No central management of device-wide security configurations
- No ability to provision corporate accounts directly into native operating system applications through MDM configuration profiles

**Mitigation:**

Application Protection Policies enforce security controls within supported applications.

If the organisation requires device-level configuration or management, an MDM deployment would be necessary.

### 2.2 Native calendar synchronisation

**Limitation:**

Native calendar synchronisation is not supported by the implemented MAM-only design.

**Impact:**

- Users cannot configure their corporate Microsoft 365 calendar through the native calendar application using the implemented solution
- Corporate calendar access remains within the supported managed application environment
- Users may need to access their calendar through Outlook instead

**Mitigation:**

The original design identifies MDM enrolment and an Exchange configuration profile as the approach for provisioning a corporate account at device level.

Native calendar synchronisation was therefore treated as a functional compromise rather than a feature of the MAM-only solution.

### 2.3 Application-level protection boundary

**Limitation:**

MAM protects organisational data within supported applications. It does not provide equivalent protection over the entire personal device.

**Impact:**

- Personal applications outside the managed application boundary are not centrally managed
- Data transferred outside the protected application boundary may no longer be subject to the same controls
- Device-wide security conditions cannot be enforced through APP alone

**Mitigation:**

- Restrict data transfers to permitted managed applications
- Prevent saving organisational documents to unrestricted local storage
- Restrict organisational web links to Microsoft Edge
- Apply conditional launch controls to supported applications

## 3. Contacts synchronisation security trade-off

### 3.1 Corporate contacts stored in native contacts

**Limitation:**

Outlook contacts synchronisation was enabled through an App Configuration Policy.

This allows organisational contact information to be written to the device's native contacts database.

**Impact:**

Synchronised corporate contact information may include:

- Names
- Telephone numbers
- Email addresses

This information exists outside the managed application boundary and may be accessible to other personal applications or personal cloud backup services.

**Mitigation:**

The original design restricted organisational data backups through the App Protection Policies.

This reduces the risk of corporate contact information being included in personal cloud backups, although it does not eliminate every possible exposure route.

**Design decision:**

Contacts synchronisation was retained to support caller identification and usability, accepting the limited exposure of corporate contact information.

## 4. Application compatibility

### 4.1 Dependence on supported applications

**Limitation:**

Application Protection Policies depend on application support for Microsoft Intune APP.

**Impact:**

- Unsupported applications cannot provide the same managed application protection
- Application behaviour may differ between iOS and Android
- Data transfer restrictions depend on the supported applications and their integration with Intune

**Mitigation:**

The solution targets the following Microsoft applications:

- Outlook
- Teams
- OneDrive
- Microsoft Edge

Application compatibility should be checked before introducing additional applications into the solution.

### 4.2 Managed browser dependency

**Limitation:**

Organisational web links are intended to open through Microsoft Edge.

**Impact:**

Users may need to install Edge before accessing organisational web links.

**Mitigation:**

Configure the App Protection Policy to direct organisational links to the managed browser and communicate the requirement to users during onboarding.

## 5. Selective wipe limitations

### 5.1 Application-level corporate data removal

**Limitation:**

App selective wipe removes organisational data protected by the managed application environment. It is not equivalent to a full device wipe.

**Impact:**

- Personal data is not intended to be removed
- Data already transferred outside the managed application boundary may not be removed by selective wipe
- The effectiveness of removal depends on the supported application and its handling of organisational data

**Mitigation:**

- Restrict data transfer into unmanaged applications
- Limit synchronisation into native applications
- Initiate selective wipe during employee offboarding
- Verify that the managed application processes the wipe request

The original implementation successfully demonstrated administrative selective wipe.

## 6. Conditional Access considerations

### 6.1 Broad policy assignment

**Limitation:**

The Conditional Access policy was configured to target all users and all resources, with the dedicated break-glass administrator account excluded.

**Impact:**

The policy has a wider scope than a deployment restricted to the `All MAM Users` group.

Users and access scenarios outside the intended BYOD population may also be affected when the other policy conditions are met.

**Mitigation:**

- Review the impact of broad policy targeting before production deployment
- Use Conditional Access report-only mode when evaluating policy changes
- Review sign-in logs to identify unexpected access restrictions
- Maintain an appropriately protected emergency access account

### 6.2 Break-glass account dependency

**Limitation:**

The dedicated administrator account was excluded from Conditional Access policies, App Protection Policies and other applicable policies to preserve emergency administrative access.

**Impact:**

The account does not receive the same application-level restrictions as standard MAM users.

**Mitigation:**

- Restrict use of the account to genuine emergency scenarios
- Protect its credentials and authentication methods
- Monitor its sign-in activity
- Test emergency access periodically

The original implementation confirms the account exclusion but does not document its authentication method or monitoring arrangements.

## 7. Testing and evidence limitations

### 7.1 Platform-specific validation

**Limitation:**

The original testing document records separate iOS and Android policies and test users, but does not consistently identify which platform was used for every test.

**Impact:**

The historical test results cannot be treated as proof that all nine tests were independently completed on both platforms.

**Mitigation:**

Repeat the test cases separately on iOS and Android and record the platform, operating system version and application version for each test.

### 7.2 SharePoint storage validation

**Limitation:**

The original local-storage test confirmed that OneDrive was available as a save destination. SharePoint was not installed on the test device.

**Impact:**

SharePoint storage behaviour was not independently verified.

**Mitigation:**

Repeat the test with SharePoint available and confirm that corporate documents can only be saved to permitted managed destinations.

### 7.3 Historical test evidence

**Limitation:**

The original testing document contains screenshots for some tests, but evidence is not available for every test.

The documentation also does not consistently record timestamps, application versions or policy revision identifiers.

**Impact:**

The historical results provide evidence of functional testing but do not constitute a fully reproducible test record.

**Mitigation:**

For future testing, record:

- Test execution date
- Device platform and operating system version
- Application version
- Policy configuration and revision
- Expected and actual outcome
- Pass, fail or inconclusive status
- Supporting sanitised screenshots or logs

## 8. Future improvements

The following improvements could be considered if the solution were developed further:

| Improvement | Benefit |
|---|---|
| Introduce MDM where justified | Enables device-level configuration and management |
| Validate all tests separately on iOS and Android | Improves confidence in platform coverage |
| Test SharePoint integration | Completes managed storage validation |
| Review Conditional Access scope | Reduces unintended access disruption |
| Improve test evidence collection | Makes validation reproducible and auditable |
| Review contacts synchronisation requirements | Reduces exposure of corporate contact information |
| Periodically test selective wipe | Improves confidence in offboarding procedures |

## 9. Conclusion

The MAM-only architecture provides a practical approach to protecting Microsoft 365 organisational data on personally owned mobile devices without requiring full device enrolment.

However, it is not a replacement for MDM where device-level management, native calendar provisioning or broader endpoint security controls are required.

The solution deliberately prioritises user privacy and application-level data protection, accepting certain functional limitations and documented security trade-offs.

These limitations should be communicated during solution design and considered when determining whether MAM-only is appropriate for an organisation.

## 10. Project status

| Area | Status |
|---|---|
| MAM-only architecture limitations | Documented |
| Native calendar limitation | Documented |
| Contacts synchronisation trade-off | Documented |
| Selective wipe limitations | Documented |
| Conditional Access considerations | Documented |
| Historical testing limitations | Documented |
| Future improvements | Identified |
