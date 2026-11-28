# Implementation and Validation Record

## Environment

- Microsoft Entra ID test tenant.
- Two dedicated test identities; account names and tenant domain are intentionally redacted.
- Evaluation licensing assigned to the test identities.
- Conditional Access and Identity Protection features used where supported by the tenant's licensing.

## Implementation sequence

1. Created two dedicated test identities for isolated policy evaluation.
2. Assigned the required lab licenses.
3. Created a user-risk policy for medium/high user risk with a require-password-change grant control.
4. Created a separate sign-in-risk policy for medium/high sign-in risk with a block grant control.
5. Configured a named location representing Nigeria.
6. Created a location-based policy targeting the second test identity and configured it to block access from the named location.
7. Performed controlled sign-in tests and reviewed policy evaluation, sign-in logs and Identity Protection records.

## Observed validation

- Risk-based policy configuration and risk evaluation were documented with screenshots.
- The user-risk flow was tested and the relevant risk evidence was captured.
- The sign-in-risk flow was exercised using a VPN/Tor-based test approach; risk classification is service-determined and not guaranteed by the test method alone.
- The location-based policy was tested using a connection geolocated to Nigeria, and the resulting sign-in evidence was captured.
- Screenshots below are the evidence references retained in the original project record.

## Evidence references

The following images are hosted as GitHub user attachments and are retained here as supporting evidence. They are not copies of tenant exports or raw sign-in log files.

### Test identity setup
![Test identity and licensing evidence](https://github.com/user-attachments/assets/5775ba29-2114-472a-b937-7da37b87ab79)
![Second test identity evidence](https://github.com/user-attachments/assets/6dc08e45-9d3b-4a16-a5cd-ae3f6bb20cd9)

### Risk policy configuration
![Risk policy configuration](https://github.com/user-attachments/assets/a1d4e6c3-513e-4d8a-8b68-3d171bc149fc)
![Risk policy configuration details](https://github.com/user-attachments/assets/0fe256cb-e128-4bb6-86ad-ec26bc65792f)
![Risk policy evaluation](https://github.com/user-attachments/assets/bc695921-ef6a-4507-b35e-b1efc95a7c9a)

### Risk testing and enforcement evidence
![User risk evidence](https://github.com/user-attachments/assets/9a73608a-d377-4179-bf2b-0195465cf537)
![User risk evidence](https://github.com/user-attachments/assets/47e5bf17-6454-4597-a68a-ecff50849e56)
![User risk evidence](https://github.com/user-attachments/assets/02260576-57f9-47de-bef0-3fa8808e338e)
![Risk simulation evidence](https://github.com/user-attachments/assets/6809ce38-fb4a-451f-acc8-b6a02ae9e5f2)
![Risk simulation evidence](https://github.com/user-attachments/assets/38c9dee0-4d27-4885-99d9-5a5dc7f37fd2)
![Risk detection evidence](https://github.com/user-attachments/assets/d352c67a-c0fd-4377-a4a1-eb1c4adb114a)
![Enforcement evidence](https://github.com/user-attachments/assets/56a91712-1fc8-41df-b6fb-bbee329a5b5f)
![Enforcement evidence](https://github.com/user-attachments/assets/2270d1bd-c4d1-4940-b52b-8680505ee407)

### Location policy configuration and testing
![Location policy configuration](https://github.com/user-attachments/assets/9bb81df0-9068-40cf-a0c6-5d91e96129f5)
![Location policy configuration](https://github.com/user-attachments/assets/286f54ff-e4df-4cff-8d74-48ee12fa3cc7)
![Location policy configuration](https://github.com/user-attachments/assets/7b4e1cc0-2139-47c2-96fe-4037aeacb454)
![Location policy configuration](https://github.com/user-attachments/assets/28a5c57b-d158-4200-b754-9bcb60b4fa3b)
![Location policy configuration](https://github.com/user-attachments/assets/1444b46c-c8f3-46ab-b930-941bb23bad5f)
![Location policy enforcement](https://github.com/user-attachments/assets/2753667f-6c6a-47a8-addd-c97c3f13906f)

## Recommendations

- Enable monitoring and alerting for risky sign-ins and risky users.
- Maintain an approved named-location inventory and review it periodically.
- Document exclusions, exceptions, owners and expiry dates.
- Evaluate policies in report-only mode before production enforcement.
- Consider Microsoft Graph automation for repeatable policy deployment and configuration drift checks.

## Limitations

- The evidence demonstrates a lab configuration and observed test outcomes, not a formal production security assessment.
- VPN/Tor use does not guarantee a risk score; risk detection is determined by Entra ID.
- The original repository contained linked screenshot assets rather than a locally stored screenshot directory. The links are preserved; the original tenant identifiers have been redacted from this consolidated record.
