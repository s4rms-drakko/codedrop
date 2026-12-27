# Privacy Policy — CodeDrop Local

**Effective date:** December 27, 2026

CodeDrop Local is a personal, local-only macOS application operated solely on the user's own device.

## Data Accessed
CodeDrop Local requests the read-only Gmail scope (`https://www.googleapis.com/auth/gmail.readonly`) solely to inspect recent incoming messages (last 5 minutes) for one-time verification codes.

## How Data Is Handled
- **No external servers or third-party sharing:** CodeDrop Local has no backend server and does not transmit, sell, share, or disclose email content or personal data to any third party.
- **In-memory processing only:** Message bodies are parsed strictly in memory to extract verification codes and are discarded immediately afterward. Verification codes are never logged or saved to disk.
- **Local credential storage:** OAuth client metadata and refresh tokens are stored only in the user's local macOS Keychain.
- **Clipboard hygiene:** If auto-copy is enabled, the copied code is cleared after 60 seconds provided the clipboard still contains that exact code.

## Revocation & Deletion
You can revoke CodeDrop Local's access at any time from your Google Account permissions settings (`https://myaccount.google.com/permissions`) and remove local Keychain entries via the app's `remove` command.

## Google API Services User Data Policy
CodeDrop Local's use of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements.
