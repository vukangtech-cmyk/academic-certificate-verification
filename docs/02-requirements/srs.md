# Phase 2: Software Requirements Specification

**Project:** An Integrated Blockchain System for Academic Certificate Verification and Monitoring
**Status:** Draft for client review

## 1. Introduction

The system is owned and run by **the college**. It registers the college's PDF certificates on a
blockchain, lets anyone verify them, and lets the college monitor issuing and verification.

## 2. Users

| Role | Description | Signs in |
|---|---|---|
| System administrator | College ICT staff; manages accounts and issuer wallets | Yes |
| Registrar (issuer) | Prepares, issues, revokes and replaces certificates | Yes, plus MetaMask |
| Management | Views the monitoring dashboard and reports | Yes |
| Graduate | Receives the PDF and shares it | No |
| Verifier | Employer or other institution checking a certificate | No |

## 3. Functional requirements

Priority: **M** must have for the deadline, **S** should have, **C** could have later.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Users with accounts sign in; access depends on role | M |
| FR-02 | The administrator adds and disables user accounts | M |
| FR-03 | The administrator authorises and removes issuer wallets on the smart contract | M |
| FR-04 | The registrar uploads a certificate PDF with its details | M |
| FR-05 | The system gives each certificate a unique ID and places the ID and a QR code on the PDF | M |
| FR-06 | The system computes the SHA-256 hash of the final PDF, and the registrar signs its registration in MetaMask | M |
| FR-07 | The registrar downloads the final PDF for the graduate | M |
| FR-08 | The registrar issues many certificates in one batch | S |
| FR-09 | A verifier uploads a PDF and gets: Valid, Revoked, Replaced or Not found | M |
| FR-10 | A verifier scans the QR code or enters the ID and sees the status and key details | M |
| FR-11 | The registrar revokes a certificate and records the reason | M |
| FR-12 | The registrar replaces a certificate; the old one points to the new one | S |
| FR-13 | The system logs every verification with time, method and result | M |
| FR-14 | The dashboard shows certificates issued, revoked and verified, and failed checks | M |
| FR-15 | The system alerts on repeated failed checks and on revoked certificates being checked | S |
| FR-16 | Reports can be filtered by date and exported as CSV | S |
| FR-17 | The system emails the certificate to the graduate | C |

## 4. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 Security | Passwords are hashed; all traffic uses HTTPS; the server never holds issuer private keys |
| NFR-02 Privacy | No personal data on the blockchain; public verification shows only name, programme, award and year |
| NFR-03 Performance | A verification result appears within 5 seconds for a PDF up to 5 MB |
| NFR-04 Availability | Public verification is available 99% of the time during the pilot |
| NFR-05 Usability | Verification needs no account and works on a phone |
| NFR-06 Integrity | Every issue, revocation and replacement is traceable to a wallet and time |
| NFR-07 Recovery | Off-chain data is backed up daily and restore is tested |

## 5. Business rules

1. Only an authorised wallet can issue, revoke or replace.
2. A registered hash cannot be registered again.
3. Records are never deleted; mistakes are revoked or replaced.
4. The verified file must be the exact issued PDF. A scan, photo, re-saved or edited copy
   will not match by upload. It must be checked by QR code or ID, and the verifier compares
   the details shown with the document.

## 6. Acceptance criteria

| Test | Expected result |
|---|---|
| Upload an issued PDF | Valid |
| Change anything in that PDF and upload it | Not found |
| Upload a revoked certificate | Revoked, with the date |
| Issue from an unauthorised wallet | Rejected |
| Scan the QR code on an issued PDF | Status and key details shown |

## 7. Assumptions (to be confirmed by the client)

- One college, not several institutions.
- Certificates are produced as PDF outside this system, which adds the ID and QR code.
- The details entered are name, registration number, programme, award and graduation year.
- Space is available on the certificate layout for a QR code.
- The college accepts that verifiers see the details listed in NFR-02.

## 8. Open items

- Deadline date
- Name of the college
- Number of certificates issued each year
- Sample certificate PDF (with real personal data removed)
