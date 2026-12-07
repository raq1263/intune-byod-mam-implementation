
# MAM Solution Test Plan

## 1. Purpose

This document defines the functional and security test cases used to validate the Microsoft Intune Mobile Application Management (MAM) solution.

The solution is designed to allow employees to access Microsoft 365 resources from personally owned iOS and Android devices without enrolling those devices into Intune.

Testing focuses on:

- Application-level data protection
- Separation of corporate and personal data
- Authentication and application access requirements
- Outlook contacts synchronisation
- Restrictions on native calendar access
- Managed browser enforcement
- Administrative selective wipe
- Device enrolment restrictions

The original implementation and test evidence are documented in the accompanying MAM Solution Design document.

## 2. Test environment

| Component | Configuration |
|---|---|
| Identity provider | Microsoft Entra ID |
| Device management | Microsoft Intune |
| Mobile platforms | iOS and Android |
| Application protection | Intune App Protection Policies |
| Application configuration | Intune App Configuration Policies |
| Access control | Microsoft Entra Conditional Access |
| User assignment | `All MAM Users` dynamic group |
| Microsoft 365 applications | Outlook, Teams, OneDrive and Edge |
| Device ownership | Personally owned devices |
| Device enrolment | Blocked |

The original implementation used separate App Protection Policies for iOS and Android.

The original design document identifies an Android test user and an iOS test user. However, it does not consistently identify which platform was used for each individual test.

## 3. Test approach

Each test is designed to validate a specific security or functional requirement.

Testing follows this process:

1. Confirm the relevant policy is assigned and configured
2. Sign in using an appropriately licensed test account
3. Perform the test steps
4. Observe the application behaviour
5. Compare the actual behaviour against the expected outcome
6. Record the result and supporting evidence

### Result classifications

| Result | Meaning |
|---|---|
| Pass | Actual behaviour matches the expected outcome |
| Fail | Actual behaviour does not match the expected outcome |
| Not tested | Test has not been performed |
| Inconclusive | Available evidence is insufficient to establish the outcome |

## 4. Functional and security test cases

### TC-01: Block copying corporate data into unmanaged applications

**Objective:** Verify that corporate data cannot be transferred from a managed application into an unmanaged personal application.

**Preconditions:**
- Outlook is installed and configured
- The applicable App Protection Policy is assigned
- A personal application such as Notes is available

**Test steps:**
1. Sign in to Outlook using the test account
2. Open an email containing text
3. Copy text from the email
4. Open the personal Notes application
5. Attempt to paste the copied text

**Expected outcome:**
- The paste operation is blocked
- The user receives an error or restriction message

**Security requirement:** Prevent corporate data leakage into unmanaged applications

### TC-02: Allow data transfer between managed applications

**Objective:** Verify that corporate data can be transferred between applications permitted by the App Protection Policy.

**Preconditions:**
- Outlook and Teams are installed
- Both applications have the applicable App Protection Policy

**Test steps:**
1. Sign in to Outlook
2. Open an email containing text
3. Copy text from the email
4. Open a Teams chat
5. Attempt to paste the copied text

**Expected outcome:**
- The copied text can be pasted into Teams
- Data transfer between permitted managed applications remains functional

**Security requirement:** Maintain productivity while restricting transfers to unmanaged applications

### TC-03: Enforce application PIN authentication

**Objective:** Verify that users must configure an application PIN before accessing corporate data.

**Preconditions:**
- Outlook is installed
- The applicable App Protection Policy is assigned
- PIN for access is configured as required

**Test steps:**
1. Install Outlook on the test device
2. Sign in using the test account
3. Observe the application access prompt
4. Attempt to continue without configuring the required PIN
5. Configure the requested PIN

**Expected outcome:**
- The application prompts the user to create a passcode
- Access proceeds after the required authentication setup is completed

**Security requirement:** Enforce application-level authentication

### TC-04: Restrict saving corporate documents to local storage

**Objective:** Verify that corporate documents cannot be saved to unrestricted personal device storage.

**Preconditions:**
- Outlook is installed and configured
- The applicable App Protection Policy is assigned
- An email contains a corporate document attachment

**Test steps:**
1. Open the email containing the attachment in Outlook
2. Select the attachment's save or sharing option
3. Review the available storage destinations
4. Attempt to save the document to a local or personal storage location

**Expected outcome:**
- Saving to unrestricted local storage is prevented
- Permitted managed storage destinations, such as OneDrive or SharePoint, are offered

**Recorded qualification:**
- The original test only showed OneDrive as an available destination
- SharePoint was not installed on the test device, so its behaviour was not independently verified

**Security requirement:** Prevent corporate documents from being saved to unmanaged storage

### TC-05: Enforce multifactor authentication setup

**Objective:** Verify that the user is prompted to configure multifactor authentication when accessing Microsoft 365.

**Preconditions:**
- A test account is subject to the applicable authentication requirements
- Microsoft Authenticator is available for installation

**Test steps:**
1. Open Outlook
2. Sign in using the test account
3. Observe whether the user is prompted to configure MFA
4. Install Microsoft Authenticator when prompted
5. Complete the authentication registration process

**Expected outcome:**
- The user is prompted to configure MFA
- Authentication setup completes successfully

**Security requirement:** Strengthen identity verification during access to corporate resources

### TC-06: Synchronise Outlook contacts to the native contacts application

**Objective:** Verify that Outlook contacts synchronisation works as intended.

**Preconditions:**
- Outlook is installed and configured
- The applicable App Configuration Policy is assigned
- Contacts synchronisation is enabled

**Test steps:**
1. Open Outlook
2. Navigate to Outlook settings
3. Open the Contacts settings
4. Activate contacts synchronisation if required
5. Check the native contacts application for synchronised Outlook contacts

**Expected outcome:**
- Outlook contacts are synchronised to the device's native contacts application
- The synchronisation functionality works as intended

**Security consideration:**
- Synchronised corporate contact information is written outside the managed application boundary
- This creates a limited data exposure risk that must be considered in the solution design

### TC-07: Prevent access to the corporate calendar through the native calendar application

**Objective:** Verify that users cannot configure their corporate Microsoft 365 calendar in the native calendar application under the MAM-only design.

**Preconditions:**
- Outlook is installed
- Native calendar synchronisation is not enabled
- The device is not enrolled into Intune

**Test steps:**
1. Open the native iOS calendar application
2. Attempt to add or configure the Microsoft 365 account
3. Observe the authentication or access response

**Expected outcome:**
- The user cannot configure the corporate calendar through the native calendar application
- The user receives an error or access restriction message

**Security requirement:** Keep corporate calendar access within the supported managed application boundary

### TC-08: Enforce Microsoft Edge for organisational web links

**Objective:** Verify that organisational web links are opened through the managed Microsoft Edge application.

**Preconditions:**
- Outlook is installed
- Microsoft Edge is available
- The applicable App Protection Policy is assigned
- Managed browser restrictions are configured

**Test steps:**
1. Open an email containing a web link in Outlook
2. Select the web link
3. Observe the application handling the link
4. Follow the prompt to install Microsoft Edge if it is not already installed

**Expected outcome:**
- The user is prompted to install or use Microsoft Edge
- Organisational web links are directed to the managed browser

**Security requirement:** Keep organisational web access within the managed application boundary

### TC-09: Perform administrative selective wipe

**Objective:** Verify that an administrator can remove organisational application data from a selected user's device without requiring a full device wipe.

**Preconditions:**
- The test user has signed in to an APP-managed application
- The application contains corporate data
- The administrator has the necessary Intune permissions

**Test steps:**
1. Open the Intune admin centre
2. Locate the user's managed application data
3. Initiate an App selective wipe request
4. Allow the user application to process the request
5. Observe the application response
6. Verify that organisational data has been removed

**Expected outcome:**
- The application processes the selective wipe request
- Organisational data is removed from the affected application
- Personal device data remains unaffected

**Security requirement:** Support secure user offboarding and corporate data removal

## 5. Additional tests recommended for complete validation

The following tests are relevant to the documented solution but were not individually recorded in the original testing table. They should not be represented as completed until independently performed.

| Test ID | Test scenario | Expected outcome |
|---|---|---|
| TC-10 | Attempt personal iOS device enrolment | Enrolment blocked |
| TC-11 | Attempt personal Android device enrolment | Enrolment blocked |
| TC-12 | Attempt corporate-owned iOS device enrolment | Enrolment blocked |
| TC-13 | Attempt corporate-owned Android device enrolment | Enrolment blocked |
| TC-14 | Attempt access from an application without applicable APP | Access denied where Conditional Access applies |
| TC-15 | Attempt access from a rooted or jailbroken device | Access blocked according to the configured conditional launch action |
| TC-16 | Attempt access from a device below the configured minimum OS version | Access blocked according to the configured conditional launch action |
| TC-17 | Test APP reauthentication after inactivity | Access requirements are reapplied after the configured inactivity period |
| TC-18 | Test organisational data protection during offline access | Behaviour matches the configured offline grace period |

## 6. Evidence requirements

Where permitted, retain sanitised evidence for each test.

Suitable evidence includes:

- Screenshots of application prompts and restriction messages
- Screenshots of permitted and blocked data transfer behaviour
- Intune policy configuration screenshots
- Conditional Access sign-in logs
- App selective wipe confirmation
- Test execution notes

All evidence must be sanitised before publication.

Do not publish:
- Real user names or email addresses
- Tenant identifiers or organisation-specific information
- Authentication tokens, credentials or secrets
- Confidential employer configuration details

## 7. Test execution status

The original implementation document records nine functional tests as passed.

The results, qualifications and available evidence are documented separately in `test-results.md`.

Additional tests listed in section 5 remain unverified unless supported by separate test evidence.

## 8. Limitations

The original test documentation does not consistently identify the platform used for each individual test.

The original results also do not provide detailed timestamps, application versions or policy revision identifiers.

Consequently, the recorded results demonstrate historical functional testing but should not be presented as a complete, independently reproducible test cycle across both iOS and Android.
