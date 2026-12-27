# CodeDrop Local

A local-only, read-only macOS utility that watches your own Gmail inboxes via the Gmail API (`gmail.readonly`) and surfaces fresh email verification codes as native macOS notifications.

## Highlights
- **Strictly read-only:** Uses `https://www.googleapis.com/auth/gmail.readonly` only. Never sends, deletes, labels, or modifies email.
- **100% local:** Runs entirely on your Mac with zero remote servers, relays, or analytics.
- **Keychain-backed:** OAuth client credentials and refresh tokens are stored exclusively in macOS Keychain.
- **In-memory only:** Email bodies are discarded immediately after code extraction; codes are never logged to disk.

## Privacy Policy
See [PRIVACY.md](PRIVACY.md).
