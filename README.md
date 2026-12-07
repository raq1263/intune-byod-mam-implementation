
# Microsoft Intune BYOD MAM Implementation

## Project overview

This project demonstrates the design and implementation of a Microsoft Intune Mobile Application Management (MAM) solution for personally owned iOS and Android devices.

The objective is to enable employees to access corporate Microsoft 365 applications securely without requiring full device enrolment into Microsoft Intune.

## Business requirements

Organisations supporting Bring Your Own Device (BYOD) arrangements must balance employee privacy with corporate data security.

Key requirements include:

- Protect corporate information on personally owned devices
- Prevent unauthorised transfer of corporate data
- Maintain separation between personal and corporate information
- Enforce application-level security controls
- Restrict unauthorised device enrolment
- Provide secure access to Microsoft 365 applications

## Solution architecture

The solution uses Microsoft Entra ID and Microsoft Intune to manage application-level security.

Core components:

| Component | Purpose |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Microsoft Intune | Application management |
| App Protection Policies | Corporate data protection |
| App Configuration Policies | Application configuration |
| Conditional Access | Access enforcement |
| Dynamic security groups | Policy targeting |

## Technologies

- Microsoft Intune
- Microsoft Entra ID
- Microsoft 365
- Microsoft Conditional Access
- Microsoft Outlook
- Microsoft Teams
- PowerShell

## Repository structure

- `architecture/` - Solution architecture and design
- `configuration/` - Policy configuration documentation
- `testing/` - Testing methodology and results
- `evidence/` - Implementation evidence and validation records

## Security considerations

The solution considers:

- Application-level data protection
- Identity-based access controls
- Corporate and personal data separation
- Application authentication requirements
- Selective removal of corporate application data
- Device enrolment restrictions

## Testing and validation

Testing documentation will cover:

- Application protection policy behaviour
- Managed application configuration
- Data transfer restrictions
- Authentication and access controls
- Corporate data removal

## Project status

Documentation and technical validation are being developed incrementally.

## Disclaimer

This is an independent technical portfolio project. Any configuration examples are sanitised or fictionalised and contain no confidential organisational information.
