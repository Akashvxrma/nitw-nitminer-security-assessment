# 01 - Exposed Production Environment Secrets

- **Target:** `https://www.nitminer.com` (TrustInn / NITMINER)
- **Severity:** Critical (unredacted production credentials exposed)
- **Evidence:**
  - [exposed-env-production-config.jpg](../evidence/screenshots/exposed-env-production-config.jpg)
  - Local file `env.production` (excluded from Git via `.gitignore`)

## Summary

A production environment configuration file (`env.production`) containing live service credentials and signing secrets for `https://www.nitminer.com` was exposed.

## Exposed Credential Categories (Redacted)

- **Database:** `MONGODB_URI` (`mongodb+srv://...` pointing to the `trustinn` database)
- **Authentication / Session Signing:** `JWT_SECRET`, `NEXTAUTH_SECRET`
- **SMTP Email:** `SMTP_USER` (`nitminer@nitw.ac.in`), `SMTP_PASSWORD`
- **OAuth:** `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`
- **Payments:** `RAZORPAY_KEY_ID` (`rzp_live_...`), `RAZORPAY_KEY_SECRET`
- **Media Storage:** `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
- **AI Integration:** `NEXT_PUBLIC_PERPLEXITY_API_KEY`

## Remediation Notes

1. Rotate all exposed credentials, API keys, database passwords, SMTP app passwords, OAuth client secrets, and JWT/NextAuth signing secrets immediately.
2. Ensure environment files are never served publicly or committed to source control.
