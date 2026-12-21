# Secret Rotation & Git History Purge Runbook

> **Note:** Per project decision, key rotation and git history purge are deferred until Long creates fresh keys. **Do not run the `git filter-repo` commands below until all exposed secrets have been rotated.**

---

## 1. Secret Scan Findings (Legacy Repos)

> Scan method: Git history & working-tree inspection across `BE-Dentist` and `FE-Dentist` (`gitleaks` / `trufflehog` were not installed on the local machine; install via `brew install gitleaks` to run an automated entropy sweep).

| Repo | File | Commit(s) / Status | Secret Type |
|---|---|---|---|
| `BE-Dentist` | `config/paymentConfig.js` (lines 4–30) | Still in `HEAD` | MoMo `partnerCode`, `accessKey`, `secretKey`; ZaloPay `app_id`, `key1`, `key2`; VNPay `tmnCode`, `secureSecret` |
| `BE-Dentist` | `config.env` | Committed in `cab0bdd`..`ed971cf`, deleted in `522d824` (present in git history) | MongoDB URI/password, JWT secrets, Gmail SMTP password, Cloudinary keys, Twilio SID/token, Google/Facebook OAuth secrets |
| `BE-Dentist` | `.github/workflows/cicd.yml` | Committed in `72faa0d`..`1c31db1` | Docker/SSH/env passing patterns (audit `DOCKER_PASSWORD` / `DATABASE_PASSWORD` usage) |
| `FE-Dentist` | `.env` | Committed in `fe1b772`, `2db6849`, `c67a8c8` (present in git history) | Google Maps API key, Auth0 domain/client ID, Google OAuth Client ID, Facebook App ID |
| `FE-Dentist` | `src/utils/constants.js` | Prior to `5dd9c0a` (present in git history) | Hardcoded Google Maps, Auth0, Google OAuth, Facebook App ID |

---

## 2. Where to Rotate Each Secret

1. **MoMo Sandbox / Merchant:** MoMo Business Portal (`business.momo.vn`) → Integration → Regenerate `accessKey` & `secretKey`.
2. **ZaloPay Sandbox / Merchant:** ZaloPay Merchant Portal (`mc.zalopay.vn`) → App Info → Regenerate `key1` & `key2`.
3. **VNPay Sandbox / Merchant:** VNPay Merchant Portal (`sandbox.vnpayment.vn`) → Configuration → Request new `vnp_HashSecret`.
4. **Google OAuth:** Google Cloud Console → APIs & Services → Credentials → OAuth 2.0 Client IDs → Reset Client Secret (and restrict Authorized JavaScript Origins / Redirect URIs).
5. **Facebook App:** Meta for Developers (`developers.facebook.com`) → App Settings → Basic → Reset App Secret.
6. **Twilio:** Twilio Console → Account → API Keys & Tokens → Rotate Auth Token (or disable if SMS stays off).
7. **Gmail App Password:** Google Account → Security → 2-Step Verification → App Passwords → Revoke old password and generate a new one.
8. **Cloudinary:** Cloudinary Console → Settings → Access Keys → Regenerate API Secret.
9. **Sentry DSN:** Sentry → Project Settings → Client Keys (DSN) → Revoke old DSN and create a new one.
10. **JWT Signing Keys:** Generate new asymmetric ES256/EdDSA key pairs for v2 (`openssl ecparam -name prime256v1 -genkey -noout`).
11. **Database Passwords (MongoDB Atlas / Local):** MongoDB Atlas → Database Access → Edit User Password (and rotate local `.env` / `config.env` passwords).
12. **AWS KMS (if enabled later):** AWS IAM → Rotate access keys / schedule KMS key rotation.

---

## 3. Prepared `git filter-repo` Commands (Run ONLY After Rotating Keys)

Install `git-filter-repo`:
```bash
brew install git-filter-repo
```

### Purge `BE-Dentist` history (run on a fresh mirror clone)
```bash
git clone --mirror https://github.com/ThanhLong1512/BE-Dentist.git BE-Dentist-mirror.git
cd BE-Dentist-mirror.git

# Remove config.env and replace hardcoded paymentConfig.js secrets
git filter-repo --invert-paths --path config.env --force

# Force-push cleaned history (notify collaborators first)
git push --force --all
git push --force --tags
```
*(Note: Also remove hardcoded keys from `config/paymentConfig.js` in `HEAD` or replace them with `process.env.*` before pushing, or strip `config/paymentConfig.js` from history if desired.)*

### Purge `FE-Dentist` history (run on a fresh mirror clone)
```bash
git clone --mirror https://github.com/ThanhLong1512/FE-Dentist.git FE-Dentist-mirror.git
cd FE-Dentist-mirror.git

git filter-repo --invert-paths --path .env --force

# Optional: replace old hardcoded strings in src/utils/constants.js history
# printf 'OLD_SECRET==>REDACTED\n' > replacements.txt
# git filter-repo --replace-text replacements.txt --force

git push --force --all
git push --force --tags
```
