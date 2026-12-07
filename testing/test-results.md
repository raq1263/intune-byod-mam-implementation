# MAM Solution Test Results

## 1. Overview

This document records the historical test results from the Microsoft Intune Mobile Application Management (MAM) implementation.

Testing was conducted to verify that users could access Microsoft 365 resources from personally owned iOS and Android devices without full device enrolment, while maintaining application-level data protection.

The original implementation document records nine functional tests. All nine were marked as passed.

These results represent the original test execution and have not been independently reproduced in a personal lab.

## 2. Test summary

| Metric | Result |
|---|---:|
| Total tests recorded | 9 |
| Passed | 9 |
| Failed | 0 |
| Not recorded | 0 |
| Overall recorded pass rate | 100% |

**Important:** The 100% pass rate applies only to the nine tests recorded in the original test document. It does not represent complete validation of every solution requirement or both mobile platforms independently.

## 3. Detailed test results

### TR-01: Copy text from Outlook into Notes

**Objective:** Verify that corporate data cannot be copied from Outlook into an unmanaged personal application.

**Test steps:**
1. Sign in to Outlook
2. Copy text from an email
3. Open the personal Notes application
4. Attempt to paste the copied text

**Expected outcome:**
- The paste operation is blocked
- An error message is displayed

**Actual outcome:**
- Pasting into Notes was blocked
- The application displayed an error message

**Result:** PASS

**Security outcome:** The App Protection Policy successfully restricted data transfer from Outlook into an unmanaged application.

### TR-02: Require an application PIN

**Objective:** Verify that users must configure an application passcode before accessing corporate data.

**Test steps:**
1. Install Outlook
2. Sign in using the test account
3. Observe the authentication prompt

**Expected outcome:**
- The user is prompted to create an application passcode

**Actual outcome:**
- Outlook prompted the user to configure a passcode

**Result:** PASS

**Security outcome:** Application-level authentication was enforced as configured.

### TR-03: Restrict saving corporate documents to local storage

**Objective:** Verify that corporate documents cannot be saved to unrestricted local device storage.

**Test steps:**
1. Open an email containing a document attachment in Outlook
2. Attempt to save the document
3. Review the available storage destinations

**Expected outcome:**
- Only permitted managed storage destinations, such as OneDrive or SharePoint, are available

**Actual outcome:**
- OneDrive was the available save destination
- The user could not save the document to unrestricted local storage

**Result:** PASS, with qualification

**Limitation:**
- SharePoint was not installed on the test device
- Its availability and behaviour were therefore not independently verified
- No screenshot was available for this test

**Security outcome:** The test demonstrated restriction of unrestricted local storage, but did not validate every intended managed storage destination.

### TR-04: Copy text from Outlook into Teams

**Objective:** Verify that corporate data can be transferred between permitted managed applications.

**Test steps:**
1. Copy text from an Outlook email
2. Open a Teams chat
3. Attempt to paste the copied text

**Expected outcome:**
- Pasting into Teams is permitted

**Actual outcome:**
- The copied text was pasted into Teams successfully
- No restriction was encountered

**Result:** PASS

**Security outcome:** The policy allowed data transfer between permitted managed applications while restricting transfer into unmanaged applications.

### TR-05: Require multifactor authentication

**Objective:** Verify that users are prompted to configure MFA when accessing Microsoft 365.

**Test steps:**
1. Open Outlook
2. Sign in using the test account
3. Observe the MFA registration prompt
4. Install Microsoft Authenticator
5. Complete the authentication setup

**Expected outcome:**
- The user is prompted to configure MFA
- Registration completes successfully

**Actual outcome:**
- The user was prompted to install Microsoft Authenticator
- Authentication registration was completed

**Result:** PASS

**Security outcome:** The authentication setup process was successfully completed.

### TR-06: Synchronise Outlook contacts to native contacts

**Objective:** Verify that Outlook contacts synchronisation works through the App Configuration Policy.

**Test steps:**
1. Open Outlook settings
2. Navigate to Contacts
3. Activate contacts synchronisation
4. Check the device's native contacts application

**Expected outcome:**
- Outlook contacts are synchronised to the native contacts application

**Actual outcome:**
- Contacts associated with email recipients who had sent emails were synchronised to the native contacts application

**Result:** PASS

**Security consideration:**
- Synchronised corporate contact information is written outside the managed application boundary
- This introduces a limited exposure of corporate names, telephone numbers and email addresses to the personal side of the device

### TR-07: Prevent corporate calendar access through the native calendar application

**Objective:** Verify that users cannot configure their corporate Microsoft 365 calendar through the native calendar application.

**Test steps:**
1. Open the native iOS Calendar application
2. Attempt to add a Microsoft 365 calendar account
3. Observe the authentication response

**Expected outcome:**
- The user cannot configure the corporate calendar through the native calendar application

**Actual outcome:**
- The user received an error when attempting to configure the corporate calendar
- The native calendar application could not complete the account setup

**Result:** PASS

**Security outcome:** Corporate calendar access remained within the intended managed application boundary.

### TR-08: Enforce Microsoft Edge for organisational web links

**Objective:** Verify that organisational web links are opened through Microsoft Edge.

**Test steps:**
1. Open an email containing a web link in Outlook
2. Select the link
3. Observe the application handling the link

**Expected outcome:**
- The user is prompted to install Microsoft Edge if it is not already installed

**Actual outcome:**
- The user received a prompt to install Microsoft Edge
- The organisational web link was directed towards the managed browser

**Result:** PASS

**Security outcome:** The managed browser requirement was enforced for organisational web links.

### TR-09: Perform administrative selective wipe

**Objective:** Verify that an administrator can remove corporate application data from a selected user.

**Test steps:**
1. Open the Intune admin centre
2. Create an App selective wipe request for the selected user
3. Allow the application to process the request
4. Observe the user-facing notification
5. Verify that corporate application data has been removed

**Expected outcome:**
- Corporate application data is removed from the selected user's managed applications
- Personal device data remains unaffected

**Actual outcome:**
- The application processed the selective wipe request
- The user received a notification indicating that organisational data had been removed
- The affected application data was wiped

**Result:** PASS

**Security outcome:** The administrative selective wipe capability was successfully demonstrated.

## 4. Overall findings

The historical testing demonstrated the principal functional objectives of the MAM solution.

### Data protection

- Copying corporate text into unmanaged Notes was blocked
- Copying corporate text into managed Teams was permitted
- Saving corporate documents to unrestricted local storage was prevented
- Organisational web links were directed towards Microsoft Edge

### Authentication

- Application PIN configuration was enforced
- MFA registration was successfully completed

### Application configuration

- Outlook contacts synchronisation worked
- Native calendar account configuration was restricted

### Offboarding

- Administrative App selective wipe successfully removed organisational application data

## 5. Limitations and observations

### Platform coverage

The original test document identifies separate iOS and Android policies and test users.

However, it does not consistently identify the platform used for each individual test. The results should therefore not be interpreted as proof that every test was independently completed on both platforms.

### SharePoint storage

The local-storage test was marked as passed because OneDrive was available as a save destination and unrestricted local storage was prevented.

SharePoint was not installed on the test device, so its behaviour was not verified.

### Contacts synchronisation

Enabling Outlook contacts synchronisation introduces a deliberate security trade-off.

Corporate contact information is written to the native contacts database, outside the managed application boundary. This may expose contact information to personal applications and personal cloud backups.

The original design attempted to limit this exposure through the App Protection Policy backup restrictions.

### Calendar synchronisation

Native calendar synchronisation was not achieved through the MAM-only design.

The original solution document identifies device-level account configuration through MDM as the route for enabling native calendar synchronisation.

### Test evidence

The original test document contains screenshots for several tests. Other tests were recorded without screenshots or with limited supporting evidence.

The original document does not consistently record application versions, operating system builds, test timestamps or policy revision identifiers.

## 6. Conclusion

The nine recorded functional tests were marked as passed, demonstrating that the implemented MAM solution could enforce key application-level data protection controls while retaining essential Microsoft 365 functionality.

The testing also demonstrated the distinction between managed and unmanaged applications, the enforcement of authentication requirements, the restriction of native calendar access and the ability to perform administrative selective wipe.

The results should be understood as historical implementation evidence rather than a complete independent validation of every control across both mobile platforms.

## 7. Project status

| Area | Status |
|---|---|
| Historical functional testing | Completed |
| Recorded test results | 9 passed |
| Supporting evidence | Partially available |
| Independent reproduction | Outstanding |
| Full iOS and Android test coverage | Not independently established |
| Additional security testing | Outstanding |
