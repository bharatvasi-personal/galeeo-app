# How to Check a Downloaded File Is Genuine

**Read this in:** **English** | [हिन्दी (needs native reader review)](install-hi.md) | [తెలుగు (needs native reader review)](install-te.md)

Before installing an Android app file (`.apk`), take 30 seconds to verify it came from **Bharatvasi Tech** and was not changed on the way.

---

## 1. Download Only From the Official Source

- Official website: <https://bharatvasi.co>
- Official Android release links: listed in [README.md](../README.md) ([Releases](https://github.com/bharatvasi-personal/galeeo-app/releases/latest)).
- **Never** install a `galeeo.apk` or `galeeo-partner.apk` sent to you inside a WhatsApp chat, Telegram group, or SMS link.

---

## 2. Check the SHA-256 Value

Every official release lists a **SHA-256** checksum (a 64-character string of letters and numbers) for `galeeo-partner.apk` and `galeeo.apk`.

Compute the SHA-256 value on your file and compare it character by character with the release notes. **If even one character is different, delete the file and do not install it.**

- **Mac (Terminal):**
  ```sh
  shasum -a 256 galeeo-partner.apk
  shasum -a 256 galeeo.apk
  ```
- **Windows (Command Prompt):**
  ```bat
  certutil -hashfile galeeo-partner.apk SHA256
  certutil -hashfile galeeo.apk SHA256
  ```
- **Linux (or Termux on Android):**
  ```sh
  sha256sum galeeo-partner.apk
  sha256sum galeeo.apk
  ```
- **Android without a computer:** Open the file details in a trusted file manager that shows SHA-256 checksums, or run `sha256sum` in Termux on the downloaded file.

---

## 3. Remember What Galeeo Never Asks For

- Nobody from Galeeo will ever ask for your **6-digit sign-in code**, your **4-digit delivery handover code** (before your order is in your hands), your **UPI PIN**, or your **card number**.
- Customer UPI payments always go directly to the shop's own UPI ID shown inside the app.

---

## 4. Something Looks Suspicious?

Do not install the file. Email <support@bharatvasi.co> (or see [SECURITY.md](../SECURITY.md) for security reports).

- Back to: [Main page](../README.md) · [Android install guide](android.md) · [iPhone & iPad guide](iphone.md)
