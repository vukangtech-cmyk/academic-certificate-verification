# Phase 1: Project plan

**Project:** An Integrated Blockchain System for Academic Certificate Verification and Monitoring

## 1. Purpose

To give institutions, employers and regulators a fast and trustworthy way to confirm that an
academic certificate is genuine and still valid.

## 2. Scope

**In scope**
- Registration and approval of issuing institutions
- Issuing certificates, one at a time and in batches
- Public verification by file, certificate ID or QR code
- Revocation and replacement of certificates
- Monitoring: verification log, failed checks, alerts and reports

**Out of scope for the first release**
- Payments
- Direct integration with institutions' student information systems
- A mobile app (the web application must work on phones)

**Release path:** development on a local chain, then a public test network, then a pilot with
one institution. A wider release is decided after the pilot.

## 3. Stakeholders

| Stakeholder | Interest |
|---|---|
| Regulator or system owner | Controls which institutions may issue; needs oversight |
| Issuing institutions | Protect their reputation; reduce manual verification work |
| Graduates | Prove their qualification quickly; have their data protected |
| Employers and colleges | Trust the result without contacting the institution |

Which body acts as regulator (for example TCU or NACTVET in Tanzania) is still open and
needs consultation. No institution has been confirmed for the pilot.

## 4. Feasibility

| Area | Assessment |
|---|---|
| Technical | Feasible with Solidity, Hardhat, Node.js and MetaMask |
| Operational | Depends on institutions issuing through the system. Issuing must be simple |
| Economic | Costs: hosting, domain, transaction fees, security review. To be priced in phase 3 |
| Legal | Must comply with Tanzania's Personal Data Protection Act, 2022. To be reviewed before the pilot |
| Schedule | Feasible if delivered phase by phase |

## 5. Method

SDLC with a review at the end of each phase. Implementation is built in small increments
(contract, backend, web), each tested before the next.

## 6. Risks

| Risk | Effect | Response |
|---|---|---|
| An institution's signing key is stolen | Fake certificates are registered | Suspend the institution, revoke records, protect keys |
| Wrong data is issued | Valid-looking wrong certificate | Review before signing; revoke and reissue |
| Personal data is exposed | Legal and trust damage | Only hashes on chain; restrict access to backend data |
| Smart contract defect | Records cannot be trusted | Tests, review, security check before any public release |
| No institution adopts it | System is unused | Consult an institution early, during requirements |
| Public network fees change | Higher running cost | Batch issuing; choose a low-fee network |

## 7. Success criteria

- An altered file is never reported as genuine
- A revoked certificate is always reported as revoked
- A verifier gets a result without creating an account
- No personal data is stored on the blockchain
- A pilot institution can issue and revoke without developer help

## 8. Open questions for phase 2

1. Who owns and runs the system?
2. Which institution will be consulted or join the pilot?
3. What appears on a certificate, and in what format is it issued?
4. Is there a required submission date?
