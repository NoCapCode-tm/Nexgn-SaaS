# Nexgn Sign (`sign.nexgn.cloud`)

> **Public GitHub Repository Setup Pack** is included at the bottom of this file (Repository Description, About URL, Topics/Tags, and Release Tag/Label + Release Notes) so you can update your public GitHub repository safely without exposing internal engineering details.

---

## Product Overview

**Nexgn Sign** is the web application for the **Nexgn** digital agreement and e-signature platform, enabling individuals, startups, agencies, and enterprise teams to prepare, route, sign, track, and store legally binding agreements without friction.

- **Web Application:** https://sign.nexgn.cloud
- **Official Website:** https://nexgn.cloud
- **System Status:** https://status.nexgn.cloud
- **Support:** gateway@nexgn.cloud

---

## Core Platform Capabilities

### 1. Document Studio & Interactive Agreement Editor
- **Unified Two-Step Send & Sign Workflow:** Prepare multi-document signing requests or instant self-sign agreements (`Sign Yourself`) in a clean, guided flow.
- **PDF Page Controls:** Append/merge additional PDF files directly inside the studio, rotate individual pages (`90°` clockwise) with automatic field coordinate alignment, and remove unwanted pages before sending.
- **Interactive Field Widgets:** Place, resize, move, and configure `Signature`, `Text`, `Date`, `Name`, `Email`, and `Number` widgets assigned cleanly per signer role.
- **Cross-Page Widget Duplication:** Clone fields onto the next page, all pages except page 1, all except first & last pages, or hand-picked pages in one action.
- **4K-to-Mobile Responsive Studio:** Full touch drag-and-drop widget placement, tap-to-insert viewport targeting, pinch/toolbar zoom (`50%–200%`), and touch-friendly handles across 4K desktop displays down to `320px` mobile screens.

### 2. Multi-Signer Routing, Sequential Signing & Scheduler
- **Sequential & Parallel Signing Orders:** Configure ordered approval/signing chains (`Step 1 -> Step 2 -> ...`) or simultaneous multi-party signing.
- **Scheduled Dispatching:** Pick an exact future date and time window (with timezone awareness) to automatically dispatch agreements when ready.
- **Live Lifecycle Tracking:** Track agreement progress across Pending, Partially Signed, Completed/Signed, Declined, Revoked, and Expired states with instant automated email reminders and one-click revocation.
- **Signer Self-Serve Controls:** Download active or completed packages, decline with optional reason feedback, and view status in real time.

### 3. Frictionless External Signing Experience
- **Zero-Account Recipient Signing:** Recipients open their private signing link on desktop or mobile browsers without registration.
- **Informed ESIGN Consent Gate:** Clear disclosure before signature capture to support legal enforceability.
- **Rich Signature Capture Studio:** Draw freehand signatures, type signatures across **4 signature fonts** with standard ink colors, or upload signature images—kept saved in the session signature vault for multi-field documents.
- **Signed Confirmation & Document Preservation:** Smooth completion workflow with instant PDF & Audit Certificate download access and clear banners for already-signed or revoked links.

### 4. Reusable Templates & Contact Directory
- **Template Library:** Save standardized agreements (NDAs, offer letters, MSAs, vendor agreements) with pre-placed signer roles and fields for rapid reuse.
- **Contact Book / Directory:** Maintain verified recipient profiles for instant signer autofill during agreement creation.

### 5. NexVault & Bring Your Own Storage (Google Drive Sync)
- **Google Drive Integration:** Automatically sync executed PDFs and forensic audit certificates directly into your organization's connected Google Drive workspace (`My Drive / Nexgn`) for full data ownership.
- **Auto-Folder Routing & Naming Rules:** Organize synced files automatically by flat directory, year/month hierarchy, or category with customizable filename templates and separate or merged audit certificate modes.
- **Flexible Storage Tiers:** Choose between Bring Your Own Storage (BYOS) and dedicated managed Nexgn vault options.

### 6. Authentication, Identity & Enterprise Workspace Controls
- **Google Sign-In / Sign-Up & Email Verification:** Sign in or onboard with verified Google OAuth 2.0 (`openid`, `email`, `profile`) or verified email/password registration with self-service resend support.
- **Two-Factor Authentication (TOTP MFA):** RFC 6238 authenticator setup, backup password configuration for SSO accounts, and recovery code export.
- **Active Session Governance:** Inspect connected devices, timestamps, and revoke remote sessions from workspace security settings.
- **Role-Based Access Control (RBAC):** Invite team members (Admins & Sub-Admins) with granular module permissions, Workspace Audit Logs, and Recycle Bin recovery.
- **Transparent Plan Management & Billing:** Freemium, Starter, Business, and Enterprise subscription management with live monthly envelope meters and voucher redemption.

---

## GitHub Public Repository Update Pack (Copy-Paste Ready)

> **Security Note:** Keep the fields below high-level and product-focused. Never put API endpoints, database models, server hosts, or environment variables inside your public GitHub About/Description/Releases.

### 1. GitHub "About" Box
- **Description (158 chars):**
  `Modern cloud e-signature and agreement workflow app — mobile-ready PDF editor, sequential multi-signer routing, scheduled sends, TOTP 2FA, and Google Drive BYOS.`
- **Website:**
  `https://sign.nexgn.cloud`
- **Topics / Tags:**
  ```text
  esignature
  electronic-signature
  digital-signatures
  agreement-management
  contract-workflow
  pdf-editor
  google-drive-sync
  two-factor-authentication
  react
  saas
  ```

### 2. Recommended GitHub Release Configuration
- **Tag version:** `v1.0.0`
- **Release title:** `Nexgn Sign v1.0.0 — Modern Agreement & eSignature Platform`
- **Release Label / Checkboxes in GitHub UI:**
  - Uncheck **"Set as a pre-release"** (displays the green **`Latest`** release label publicly)
  - Optional discussion announcement enabled if Discussions are active

### 3. Ready-to-Paste Release Notes
```markdown
## What's New in Nexgn Sign v1.0.0

**Nexgn Sign** delivers a complete, responsive cloud e-signature workspace designed for individuals, agencies, and modern teams.

### Highlights
- **Google Sign-In & Sign-Up:** Fast, verified onboarding with Google SSO alongside email verification and two-factor authentication (TOTP 2FA).
- **4K-to-Mobile Agreement Editor:** Smooth pinch/button zoom, touch drag-and-drop widget placement, cross-page field duplication, and inline PDF tools (append PDFs, rotate 90° clockwise, delete pages).
- **Sequential Signing & Agreement Scheduler:** Define ordered multi-signer approval flows and schedule future agreement dispatch windows.
- **Enhanced Public Signing Experience:** Responsive mobile-to-4K signer view with legal consent confirmation and draw, type (4 signature fonts), or upload signature creation.
- **NexVault (Google Drive BYOS):** Auto-sync completed agreements and tamper-evident audit certificates straight into custom-structured folders in your own Google Drive.
- **Enterprise Governance & Billing:** Team invitations, role-based access controls, active session monitoring/revocation, recycle bin, and self-serve plan & voucher management.

### Links
- App Portal: https://sign.nexgn.cloud
- Official Website: https://nexgn.cloud
- Status: https://status.nexgn.cloud
```

---

## License & Proprietary Notice

Copyright © 2026 Nexgn (NoCapCode Inc.). All rights reserved.

This software and its associated brand assets, interface designs, and documentation are proprietary commercial intellectual property. Public visibility does not grant permission to copy, clone, redistribute, resell, or reverse engineer any part of the Nexgn platform.
