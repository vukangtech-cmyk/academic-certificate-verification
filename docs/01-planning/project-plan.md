# Phase 1: Project plan

**Project:** An Integrated Blockchain System for Academic Certificate Verification and Monitoring

## 1. Purpose

To give the college, employers and other institutions a fast and trustworthy way to confirm that an
academic certificate is genuine and still valid.

## 2. Scope

**In scope**
- Management of the college's authorised issuers
- Issuing certificates, one at a time and in batches
- Public verification by file, certificate ID or QR code
- Revocation and replacement of certificates
- Monitoring: verification log, failed checks, alerts and reports

**Out of scope for the first release**
- Payments
- Direct integration with institutions' student information systems
- A mobile app (the web application must work on phones)

**Release path:** development on a local chain, then a public test network, then a pilot with
the college. A wider release is decided after the pilot.

## 3. Stakeholders

| Stakeholder | Interest |
|---|---|
| The college (owner) | Protect its reputation; reduce manual verification work; oversight |
| Registrar staff | Issue and revoke easily and safely |
| Graduates | Prove their qualification quickly; have their data protected |
| Employers and institutions | Trust the result without contacting the college |

## 4. Feasibility

| Area | Assessment |
|---|---|
| Technical | Feasible with Solidity, Hardhat, Node.js and MetaMask |
| Operational | Depends on registrar staff issuing through the system. Issuing must be simple |
| Economic | Costs: hosting, domain, transaction fees, security review. To be priced in phase 3 |
| Legal | Must comply with Tanzania's Personal Data Protection Act, 2022. To be reviewed before the pilot |
| Schedule | There is a fixed deadline (date to be confirmed). Must-have requirements come first |

## 5. Method

SDLC with a review at the end of each phase. Implementation is built in small increments
(contract, backend, web), each tested before the next.

## 6. Risks

| Risk | Effect | Response |
|---|---|---|
| The college's signing key is stolen | Fake certificates are registered | Remove the wallet, revoke records, protect keys |
| Wrong data is issued | Valid-looking wrong certificate | Review before signing; revoke and reissue |
| Personal data is exposed | Legal and trust damage | Only hashes on chain; restrict access to backend data |
| Smart contract defect | Records cannot be trusted | Tests, review, security check before any public release |
| Deadline is missed | Client has no usable system | Build must-have requirements first |
| Public network fees change | Higher running cost | Batch issuing; choose a low-fee network |

## 7. Success criteria

- An altered file is never reported as genuine
- A revoked certificate is always reported as revoked
- A verifier gets a result without creating an account
- No personal data is stored on the blockchain
- The college can issue and revoke without developer help

## 8. Decisions and open items

- Owner: the college
- Certificate format: PDF
- There is a deadline; the date is still to be confirmed
