# Privacy Policy — Cleanup Crew

**Effective Date:** February 22, 2026
**Software:** Cleanup Crew v1.0.0
**Developer:** Sheehan CPA

---

## Overview

Cleanup Crew is a desktop application that batch-imports transactions into QuickBooks Online. This policy explains what data the Software handles and how.

## Data We Do NOT Collect

Sheehan CPA does **not** collect, transmit, or store any of your data on external servers. Specifically:

- Your QuickBooks company data stays on your machine and Intuit's servers only
- Your Excel files are read locally and never uploaded anywhere
- No usage analytics or telemetry are sent to Sheehan CPA

## Data Stored Locally

The Software may store the following data **on your local machine only**:

| Data | Location | Purpose |
|---|---|---|
| OAuth access & refresh tokens | `%APPDATA%\CleanupCrew\tokens\` (EncryptedFile mode) or RAM only (InMemory mode) | Maintain your QuickBooks Online session |
| Application logs | `logs\` folder in the install directory | Troubleshooting |
| Column mapping profiles | `%APPDATA%\CleanupCrew\` | Save your column mapping preferences |

OAuth tokens stored to disk are encrypted using Windows DPAPI, which ties them to your Windows user account.

## QuickBooks Online

When you connect to QuickBooks Online, your credentials are handled by Intuit's OAuth 2.0 service directly — Cleanup Crew never sees your Intuit password. The data you post (transactions) goes directly from your machine to Intuit's API.

Intuit's privacy policy applies to any data processed by QuickBooks Online: https://www.intuit.com/privacy/statement/

## Log Files

Application logs may contain transaction details (amounts, account names, dates) for troubleshooting purposes. Logs are stored locally and are not transmitted anywhere. You can find and delete them in the `logs\` folder in the application's install directory.

## Children's Privacy

This Software is intended for business use by adults and is not directed at children under 13.

## Changes to This Policy

We may update this Privacy Policy from time to time. Updates will be reflected in the repository linked from this document.

---

## Contact

For privacy questions or concerns, contact:

**vviani@sheehancpa.com**

---

*See also: [End User License Agreement](EULA.md)*
