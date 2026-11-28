# Location-Based Conditional Access Policy

## Policy configuration

| Setting | Configuration |
|---|---|
| Policy name | `Location_Based_Block_TestUser` |
| User assignment | Designated test identity (identifier redacted) |
| Target resources | All cloud apps |
| Named location | Nigeria |
| Included locations | Nigeria |
| Grant control | Block access |
| Policy state | Enabled |

## Purpose

Demonstrate the use of a Microsoft Entra named location as a Conditional Access condition and enforce a block decision for a designated test identity.

## Validation

- Confirm the named location is configured and selected in the policy.
- Initiate a controlled test sign-in from an address geolocated to the named location.
- Review the sign-in record and confirm the policy evaluation and block result.
- Treat VPN-based location testing as an approximation; IP geolocation and proxy detection can vary.

## Production safeguards

Country-wide blocking can affect legitimate users and should not be deployed without business justification, stakeholder approval, report-only evaluation, emergency-access exclusions and a documented exception process.
