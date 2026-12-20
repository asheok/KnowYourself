# KnowYourself — Support & FAQ

Welcome to **KnowYourself**, the 100% on-device private voice sanctuary for iPhone and iPad.

---

## Frequently Asked Questions

### 1. Where are my voice recordings and transcripts stored?
Everything stays strictly on your iPhone or iPad inside an encrypted SQLCipher database (`AES-256`). We operate no remote servers, user accounts, or analytics trackers.

### 2. How does 1-Press Quick Record work?
* **Home Screen & Lock Screen Widgets:** Tap **Record** on the Small/Medium widget, or tap anywhere on the Lock Screen circular/inline widget to start recording; tap again to stop and save.
* **Control Center & Lock Screen Controls (iOS/iPadOS 18+):** Swipe down Control Center (or long-press Lock Screen → **Customize**) → add **KnowYourself Quick Record**.
* **Action Button (Supported iPhones):** Go to **Settings → Action Button → Controls** and select **KnowYourself Quick Record**.
* **Siri & Shortcuts:** Say *"Hey Siri, Quick record in KnowYourself"* or run **Quick Record** from the **Shortcuts** app.

### 3. What is Protected Voice Vault (Blind Capture) & Quarantine Review?
When Vault Lock is enabled in **Settings → Privacy & Vault Storage**, anyone pressing Quick Record can record safely without unlocking or viewing past journal entries. Newly captured entries wait in **Quarantine** until you authenticate with Face ID, Touch ID, or Passcode and verify them.

### 4. Which AI models work best on my device?
Go to **Settings → AI & Speech**:
* **Speech-to-Text:** Choose **WhisperKit** (`Light` / `Balanced` / `Deep`) or Apple's built-in Speech engine across 100 languages.
* **On-Device Reasoning (Gemma):** On 3–4 GB RAM devices (such as iPad 9th Gen or older iPhones), we recommend **Light (`gemma3_1b`)** for fastest performance and lowest memory use.

### 5. How do Encrypted Backups work?
In **Settings → Privacy & Vault Storage**, you can create zero-knowledge `.kybackup` archives encrypted locally with your own passphrase (`AES-256-GCM` + 600,000-iteration PBKDF2-SHA256) and save them to iCloud Drive or Files. Keep your recovery passphrase safe—nobody else can decrypt your archive.

### 6. How do I restore a purchase or Lifetime Pass on a new device?
Open **Settings → Restore Purchases** while signed into the Apple ID you used for your purchase.

---

## Need Help or Want to Report a Bug?
* **GitHub Issues:** [https://github.com/asheok/KnowYourself/issues](https://github.com/asheok/KnowYourself/issues)
* **Support Email:** `privacydevelopers@gmail.com`
* **Legal:** [Privacy Policy](Privacy_Policy_IOS.md) • [Terms of Service](Terms_of_Service_IOS.md)
