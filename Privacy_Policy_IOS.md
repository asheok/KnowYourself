# Privacy Policy for KnowYourself

**Last Updated:** December 19, 2026  
**Effective Date:** December 19, 2026

KnowYourself ("we", "our", or "the App") was built with a fundamental conviction: **your most personal thoughts, voice reflections, and mental well-being belong exclusively to you.**

This Privacy Policy explains our zero-knowledge architecture and how data is processed when you use KnowYourself on iPhone and iPad.

---

## 1. Zero-Knowledge Architecture (Core Principle)

* **No Developer Servers or Accounts:** KnowYourself does not require an account and operates no remote backend databases, analytics telemetry, or ad networks.
* **100% On-Device Processing:** Audio capture, neural speech transcription, cognitive lens analysis, semantic vector indexing, and Mind-Body correlations execute directly on your Apple Silicon device.

---

## 2. Information Processed Locally on Your Device

### A. Voice Recordings & Encrypted Local Vault
* **Local Audio & Transcription:** Audio recordings are captured and transcribed locally on your device using WhisperKit and Apple's Speech framework.
* **Encrypted Storage:** Transcripts, tags, entity relationships, and metadata are stored in an encrypted SQLCipher (AES-256) database inside your device's private sandbox.
* **Permanent Deletion:** Deleting a reflection removes both the database record and the associated audio file from your device immediately.

### B. Cognitive Lenses, Ask Your Past & Optional AI Model Downloads
* **Local Reasoning:** All five reflection lenses (`CBT Reframe`, `Vent & Release`, `Decision Clarity`, `Brainstorm`, `Gratitude`), Relational Entity Knowledge Graph extraction, Weekly Mind Reviews, and "Ask Your Past" semantic retrieval run strictly on-device.
* **Public Model Weights Only:** If you choose to download an optional WhisperKit or Gemma 3 model pack (`Settings > AI & Speech`), your device fetches public read-only model files directly from GitHub / Hugging Face. **No personal recordings, transcripts, or identifiers are ever sent.**

### C. Biometric Protection, Blind Capture & Screen Privacy Shield
* **Face ID / Touch ID / Passcode:** Vault locking uses Apple's `LocalAuthentication` and Secure Enclave. KnowYourself never receives or stores your biometric data.
* **Screen Mirroring Privacy Shield:** KnowYourself monitors local screen-capture/mirroring state (`UIScreen`) solely to blur your private journal when AirPlay, external HDMI/USB-C displays, or screen recording are active.

### D. Widgets, Control Center, Action Button & Live Activities (`App Group`)
* KnowYourself uses a local Apple App Group (`group.com.akshaysheokand.knowyourself`) solely so your Home Screen Widget, Lock Screen Widget, Control Center button, Action Button, and Live Activity stay synchronized with recording state and entry counts.
* When Vault Lock is enabled, mood labels and sensitive entry text are masked (`Vault Protected`). This local container never leaves your device.

### E. Optional Apple HealthKit Telemetry
* If you explicitly enable HealthKit correlation, KnowYourself requests **read-only** access to Sleep Analysis, Heart Rate Variability (SDNN), and Resting Heart Rate to compute on-device Mind-Body correlations.
* HealthKit data is never written, sold, used for advertising, or transmitted off-device.

### F. Zero-Knowledge Encrypted Backups (`KYB1`)
* Optional manual or scheduled backups (`Settings > Privacy & Vault Storage`) are encrypted **client-side** before leaving your device using AES-256-GCM and a user-chosen recovery passphrase derived with PBKDF2-HMAC-SHA256 (600,000 iterations).
* Encrypted `.kybackup` archives may be saved locally or to your private iCloud Drive container. Without your passphrase, neither Apple nor the developer can decrypt your backup.

### G. Subscriptions & In-App Purchases
* All trials, subscriptions, and lifetime licenses are handled exclusively through Apple **StoreKit 2** (`AppTransaction` and `Transaction` verification on-device). We do not collect payment details or run external billing databases.

---

## 3. Apple Privacy Manifest (Guideline 5.1.1)

In accordance with Apple's Privacy Manifest declaration (`PrivacyInfo.xcprivacy`):
* **Tracking (`NSPrivacyTracking`):** `false`
* **Collected Data Types (`NSPrivacyCollectedDataTypes`):** None (`[]`)
* **Required Reason APIs:**
  * `NSPrivacyAccessedAPICategoryUserDefaults` (`CA92.1`): Persists local settings (language, lock mode, silence stop threshold) and shared widget status.
  * `NSPrivacyAccessedAPICategoryFileTimestamp` (`C617.1`): Manages local audio files and backup timestamps inside your app sandbox.
  * `NSPrivacyAccessedAPICategoryDiskSpace` (`85F4.1`, `E174.1`): Verifies sufficient free storage before recording audio or downloading optional offline AI models.

---

## 4. Non-Medical Wellness Disclaimer

KnowYourself is a personal reflection and cognitive journaling companion. **It is not a medical device, diagnostic service, or clinical therapy provider.** If you are experiencing acute distress or a mental health crisis, please contact local emergency services or a qualified healthcare professional.

---

## 5. Children’s Privacy

KnowYourself collects no personal data from any user regardless of age. All journal data remains exclusively under the user's local device control.

---

## 6. Changes to This Policy

Updates to this Privacy Policy will be posted in this repository with a revised "Last Updated" date.

---

## 7. Contact

Questions or security feedback:
* **Repository:** [https://github.com/asheok/KnowYourself](https://github.com/asheok/KnowYourself)
* **Support Email:** `privacydevelopers@gmail.com`
