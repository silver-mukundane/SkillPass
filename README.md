# SkillPass
# SkillPass

**A verifiable skills passport.** Issuers sign tamper-evident credentials, students keep them in a wallet and share only what they choose, and employers verify them from a link or QR code with no account and no blockchain.

## How it works

1. **Issue:** An approved issuer (university, bootcamp, mentor) signs a credential for a student.
2. **Accept:** The student gets a claim link and adds the credential to their wallet.
3. **Share:** The student picks credentials and which claims to reveal, then creates a link or QR code, optionally with an expiry.
4. **Verify:** Anyone opens the link and sees a clear status: **valid**, **expired**, **revoked**, or **invalid**.

Issuers can revoke a credential at any time, and the verification page reflects it on the next load.

## Features

- **Issuer portal:** credential templates, issuing, revoking, key rotation
- **Student wallet:** accept or reject, view, share with selective disclosure, revoke links, export data
- **Public verification page:** server-rendered HTML, works without JavaScript or login, loads fast on 3G
- **Admin console:** approve or suspend issuers, view metrics and audit log
- **Audit log:** append-only and hash-chained

## Tech stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, TypeScript, Vite |
| Backend | FastAPI, SQLAlchemy 2, Pydantic v2 (Python 3.12) |
| Database | PostgreSQL 16 |
| Signing | Ed25519 over RFC 8785 canonical JSON, W3C VC-shaped credentials |
| Issuer identity | `did:web` DIDs and a public issuer registry |

## Quick start

Requires Docker and Make.

```bash
git clone https://github.com/silver-mukundane/SkillPass
cd skillpass

make init-env   # creates .env with generated secrets
make dev        # starts Postgres, API, and web app
make seed       # loads demo data
```

Then open:

- App: http://localhost:5173
- API docs: http://localhost:8000/docs

In development, emails and SMS are not sent. Claim links and login codes appear in the in-app **Dev Inbox**.

### Demo accounts

| Role | Email |
|------|-------|
| Admin | `admin@skillpass.local` |
| Issuer | `issuer@skillpass.local` |
| Student | `student@skillpass.local` |

The password is the `DEMO_PASSWORD` value in `.env`. The seed data includes valid, expired, revoked, and offered credentials, plus sample share links.

### Useful commands

```bash
make tamper    # edit a stored credential to demo the "invalid" state
make perf-3g   # check the verification page against the 3G budget
```

## Project structure

```
backend/app/    # auth, issuers, credentials, verification, audit, admin
frontend/src/   # features: auth, issuer, wallet, share, admin
```

## Security and privacy

- Private signing keys stay on the server, encrypted at rest, and never reach the browser
- Public pages show only the claims the student chose to disclose
- Credentials use pseudonymous subject IDs, so no email or phone appears in signed data
- Rate limiting on public endpoints, strict CSP, and TLS in production
- Verification fails closed: it never shows "valid" if a check could not run

## Out of scope

Native mobile apps, blockchain anchoring, university API integrations, payments, and biometric identity checks.

## Contributing

Fork, create a branch, and open a pull request. For larger changes, please open an issue first.

## License

MIT (replace with your chosen license). See [`LICENSE`](LICENSE).
