<div align="center">
  <img src="https://api.iconify.design/tabler/key.svg?color=%23A9D066" alt="Passwords icon" width="80" height="80" />
  <h1>Passwords</h1>
  <p><strong>Protect your secrets, sometimes even from yourself.</strong></p>
  <p>
    <img alt="LifeForge module" src="https://img.shields.io/badge/LIFEFORGE-MODULE-A9D066?style=for-the-badge&labelColor=181818" />
    <img alt="Category: Confidential" src="https://img.shields.io/badge/CATEGORY-CONFIDENTIAL-A9D066?style=for-the-badge&labelColor=181818" />
    <img alt="Encrypted vault with AES-256-GCM" src="https://img.shields.io/badge/ENCRYPTED%20VAULT-AES--256--GCM-A9D066?style=for-the-badge&labelColor=181818" />
    <img alt="4 languages supported" src="https://img.shields.io/badge/I18N-4%20LANGUAGES-A9D066?style=for-the-badge&labelColor=181818" />
  </p>
  <p>
    <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
    <a href="#features">Features</a> &nbsp;·&nbsp;
    <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
    <a href="#good-to-know">Good to know</a>
  </p>
</div>

<div align="center">
  <img src="screenshots/vault.png" alt="Passwords vault showing categorized, encrypted password entries" width="100%" />
</div>

## Highlights

### 🔐 Encrypted vault, locked by a master password

Every password is encrypted in your browser before it ever reaches the server. A master password wraps your vault encryption key, and the vault stays locked until you unlock it.

### 🗂️ Organize with color-coded categories

Group entries into categories with their own icon and color, see live counts in the sidebar, filter with one click, and search by service name or website.

### 👁️ Reveal and copy safely

Keep passwords masked as dots, reveal one when you need it, or copy it straight to your clipboard without showing it on screen. Pin the accounts you use most to keep them on top.

### ♻️ Rotation and recovery built in

Set per-entry rotation intervals, get overdue reminders, rotate a password to a fresh random value in one click, rotate your master password, or recover your account with a recovery key.

## Features

### Encrypted vault & master password

- Create a master password the first time you open the module.
- Entries are encrypted client-side with your vault encryption key (AES-256-GCM) before syncing.
- Your master password protects the vault key with PBKDF2-SHA256 (600,000 iterations).
- A locked screen prompts for the master password whenever the vault is not unlocked.
- Recovery key generated when the vault is created, shown once with copy and download options.
- Recover your account with your recovery key and a new master password if you forget it.
- Rotate the master password from the header menu; the vault key is re-wrapped and a fresh recovery key is issued.

### Entry management

- Store service name, icon, color, category, website, username or email, and password.
- Built-in 16-character password generator when creating or editing an entry.
- Reveal or hide individual passwords and copy them to the clipboard.
- Pin and unpin entries to keep important accounts at the top.
- Set a password rotation interval per entry.
- Overdue passwords show a red "Last Updated" warning.
- Rotate a password in one click to generate a new random password and copy it.
- Edit or delete entries from the entry menu.
- Export decrypted entries to a CSV file while the vault is unlocked.

### Categories & search

- Create categories with custom name, color, and icon.
- Edit or delete categories from the sidebar.
- Live password counts per category.
- Filter the vault by category or show all passwords.
- Instant search across service names and websites.
- Responsive sidebar that collapses into a mobile-friendly drawer.

### Localization

Fully translated into:

- 🇬🇧 English
- 🇲🇾 Bahasa Malaysia
- 🇨🇳 简体中文 (Simplified Chinese)
- 🇹🇼 繁體中文 (Traditional Chinese)

## Screenshots

<p align="center">
  <img src="screenshots/locked.png" alt="Locked vault screen asking for the master password" width="100%" />
  <br />
  <sub><strong>Locked vault</strong> — unlock with your master password</sub>
</p>

<p align="center">
  <img src="screenshots/revealed.png" alt="Password vault with a single password revealed alongside masked entries" width="100%" />
  <br />
  <sub><strong>Reveal &amp; copy</strong> — view one password at a time, keep the rest masked</sub>
</p>

<p align="center">
  <img src="screenshots/create-password.png" alt="Create Password form with service name, icon, color, category, website, username, password, and rotation interval" width="100%" />
  <br />
  <sub><strong>New password</strong> — icon, color, category, credentials, and rotation interval</sub>
</p>

<p align="center">
  <img src="screenshots/rotate-master.png" alt="Rotate Master Password form with existing password, new password, and confirmation" width="100%" />
  <br />
  <sub><strong>Rotate master password</strong> — change the master password and get a fresh recovery key</sub>
</p>

## Good to know

- **No API keys required.** The module works as part of your self-hosted LifeForge instance.
- **Keep your recovery key safe.** Without your master password or recovery key, encrypted entries cannot be decrypted.
- **Vault unlocked on demand.** Closing or refreshing the page locks the vault again until you enter the master password.
- **Decrypted data stays local.** Password decryption and CSV export happen in your browser after unlocking.

## Links

- [LifeForge](https://github.com/LifeForge-app/lifeforge)
- [Documentation](https://docs.lifeforge.dev)
- [Module repository](https://github.com/lifeforge-app/lifeforge-module-passwords)

<div align="center">
  <sub>Part of the LifeForge module collection.</sub>
</div>
