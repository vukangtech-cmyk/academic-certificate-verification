# An Integrated Blockchain System for Academic Certificate Verification and Monitoring

A system that lets an accredited institution register a certificate
fingerprint on a blockchain, lets anyone check whether a certificate is genuine, and lets a
regulator monitor what happens.

## The problem

- Forged or altered certificates are hard to spot by looking at them.
- Checking with the issuing institution is usually manual and slow.
- Institutions and regulators have little visibility of who checks certificates and which
  checks fail.

## Objectives

**Main objective:** to design and develop an integrated blockchain system for verifying and
monitoring academic certificates.

**Specific objectives**

1. To analyse the requirements of certificate issuing and verification.
2. To design a smart contract that registers, verifies and revokes certificates.
3. To develop a web application for institutions, verifiers and the regulator.
4. To monitor verification attempts, revocations and suspicious activity.
5. To test and evaluate the prototype.

## Users

| User | What they do |
|---|---|
| Regulator (admin) | Approves or suspends institutions, watches the monitoring dashboard |
| Institution | Issues and revokes its own certificates, signing with MetaMask |
| Student | Receives the certificate file and shares it |
| Verifier (employer, college) | Uploads the file or enters its ID to check it, no account needed |

## Development process

The project follows the Software Development Life Cycle (SDLC), one phase at a time.
Each phase is reviewed before the next one starts.

| Phase | Output | Status |
|---|---|---|
| 1. Planning | [Project plan](docs/01-planning/project-plan.md) | In review |
| 2. Requirements analysis | Software Requirements Specification | Not started |
| 3. System design | Architecture, database, contract and UI design | Not started |
| 4. Implementation | Smart contract, backend, web application | Not started |
| 5. Testing | Test plan and results | Not started |
| 6. Deployment | Pilot release and user guides | Not started |
| 7. Maintenance | Monitoring, fixes, updates | Not started |

An early [architecture sketch](docs/architecture-draft.md) will be revised in phase 3.
