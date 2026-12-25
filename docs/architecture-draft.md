# Architecture

```
Browser (public/)  --signs-->  MetaMask  -->  Smart contract (contracts/)
       |                                              |
       +------------>  Backend API (backend/)  <------+
                       verification logs, reports, alerts
```

## Stack

- Smart contract: Solidity, built and tested with Hardhat
- Chain: local Hardhat network (prototype)
- Backend: Node.js
- Frontend: HTML, CSS, JavaScript
- Wallet: MetaMask

## What is stored where

| Data | On chain | Off chain |
|---|---|---|
| SHA-256 hash of the certificate file | Yes | |
| Issuing institution, issue time, status | Yes | |
| Student name, grades, the file itself | No | Kept by the institution and student |
| Verification attempts and results | No | Backend log |

Personal data stays off the chain because chain records cannot be deleted.
A verification is a read-only call and leaves no trace on chain, so the backend logs it.

## Limits

The system shows that a file matches what a registered institution issued. It cannot show
that the institution entered correct information, or that the person presenting the
certificate is its owner.
