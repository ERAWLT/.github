# 🏛️ About ERA

**ERA makes self-custody you can check.** We build the ERA Wallet, a hardware wallet the size of a bank card, and the ERA Wallet app for your phone. The device keeps your keys and shows you what you sign. The app shows your balances and prepares your transactions. And we publish the firmware's source code, so that you can rebuild a release and see that it is the one we ship.

| | | |
|---|---|---|
| 💳 **ERA Wallet** | The hardware wallet | [Website](https://era-wallet.com/) · [User Guide](https://erawlt.github.io/era-user-guide/) · [Help Center](https://chatwoot.help/hc/era-wallet) |
| 📱 **ERA Wallet app** | For iPhone and Android | [Get the app](https://app.era-wallet.com/) · [Source code](https://github.com/ERAWLT/ERA-Soft-Wallet) |
| 📦 **Firmware** | Source code and releases | [era-wallet-firmware](https://github.com/ERAWLT/era-wallet-firmware) · [Check a release](https://github.com/ERAWLT/era-wallet-firmware#check-a-release) |
| 🧩 **For developers** | Add ERA to your wallet or dApp | [Developer guide](https://erawlt.github.io/era-user-guide/10-dev-overview.html) · [TypeScript SDK](https://github.com/ERAWLT/era-connect-sdk) · [Dart SDK](https://github.com/ERAWLT/era-connect-sdk-dart) |

# 💳 The ERA Wallet

<p align="center">
  <img src="assets/ERaWallet.png" alt="ERA Wallet" width="280"/>
</p>

<p align="center">
  <img src="https://d2j6dbq0eux0bg.cloudfront.net/images/109120894/4982513277.png" alt="ERA Wallet View 1" width="200"/>
  &nbsp;&nbsp;
  <img src="https://d2j6dbq0eux0bg.cloudfront.net/images/109120894/4740677787.png" alt="ERA Wallet View 3" width="200"/>
  &nbsp;&nbsp;
  <img src="https://d2j6dbq0eux0bg.cloudfront.net/images/109120894/4740601957.png" alt="ERA Wallet View 4" width="200"/>
  &nbsp;&nbsp;
  <img src="https://d2j6dbq0eux0bg.cloudfront.net/images/109120894/4982513272.png" alt="ERA Wallet View 2" width="200"/>
  
</p>

You review a transaction on the device's own E Ink® screen and approve it there, by QR code or with a tap of your phone. Your keys stay on the device.

## ✨ Key Features

The features of firmware 2.2.1 with the ERA Wallet app, with links to the user guide.

- 🔍 **ERA Lens: read before you sign.** The device decodes the transaction itself, offline: the action, the amounts, who receives them, and the fee where the transaction states one. It marks what deserves a second look, such as an unlimited approval, and warns you before you sign when it cannot read all of it. [How a review looks](https://erawlt.github.io/era-user-guide/06-sign-ethereum.html) · [Warnings explained](https://erawlt.github.io/era-user-guide/06-warnings-explained.html)

- ✍️ **Sign by QR code or by NFC.** With QR codes signing is air-gapped: the camera reads the request, the screen shows the signature. With **Tap Sign** in the ERA Wallet app you hold your phone to the device twice instead. Both ways you see the same review and approve on the device, and your keys never leave it. Signing over NFC is off until you turn it on. There is no USB data connection, no Bluetooth and no Wi-Fi. [Signing](https://erawlt.github.io/era-user-guide/06-sign-overview.html) · [Tap Sign](https://erawlt.github.io/era-user-guide/06-tap-sign.html)

- 📱 **The ERA Wallet app, and the wallets you already use.** The [ERA Wallet app](https://app.era-wallet.com/) for iPhone and Android shows your balances, prepares transactions, connects to dApps and updates the device over NFC. The device also works by QR code with MetaMask, Rabby, OKX, Bitget, Sparrow, BlueWallet, Nunchuk, Solflare, Keplr, Tonkeeper and more. [Linking](https://erawlt.github.io/era-user-guide/05-linking-overview.html)

- 👛 **Up to 18 wallets on one device.** 10 in the main space and 8 more in the Hidden Space, each with its own seed phrase, name and icon. A wallet can also have its own password and a passphrase. [Add a wallet](https://erawlt.github.io/era-user-guide/02-add-another-wallet.html)

- 💳 **Backups you can choose.** An ERA Recovery Card, encrypted and locked with a PIN, restores a wallet with a tap. Or write the seed words on paper. Or create the wallet with Shamir shares, and keep the shares apart, on paper or on cards. [Backup methods](https://erawlt.github.io/era-user-guide/04-backup-overview.html)

- 🗝️ **Hidden Space.** A second space with its own wallets, 2FA codes and passkeys. It has a PIN of its own, and you open it from the lock screen. [Create a hidden space](https://erawlt.github.io/era-user-guide/09-hidden-space.html)

- 📖 **Address book.** Save the addresses you use under a name. When you sign, the device shows the name, and warns you when an address is blocked or only looks like a saved one. [Address book](https://erawlt.github.io/era-user-guide/03-address-book.html)

- 🔐 **Two-factor authentication.** Your ERA holds the authenticator codes (TOTP) of your online accounts, and passkeys (FIDO2) that sign you in when you hold your phone to the device: up to 40 together in each space. The Bitcoin-only firmware has no 2FA. [2FA on ERA](https://erawlt.github.io/era-user-guide/08-2fa-overview.html)

- 🌐 **Networks.** Bitcoin, Ethereum and EVM networks, Solana, TRON, XRP, Cardano, TON (GRAM), Sui, the Cosmos networks, Litecoin, Dogecoin, Dash and Bitcoin Cash. For Bitcoin there is [multisig](https://erawlt.github.io/era-user-guide/07-multisig-overview.html), and a [Bitcoin-only firmware](https://erawlt.github.io/era-user-guide/09-bitcoin-only-firmware.html). [Supported chains](https://erawlt.github.io/era-user-guide/03-supported-chains.html)

- 🛡️ **Protection.** A secure element (ATECC608) guards your keys and limits wrong PIN entries. The device runs only firmware signed by ERA, and you can [rebuild that firmware yourself](#-verify-the-firmware). A new seed mixes the device's hardware random number generators with your own touches, motion and camera, if you wish.

- 🧳 **Made to carry.** 5.5 mm thin, IP67 against water and dust, a 2.7-inch E Ink® touchscreen with a front light, wireless charging, and up to 180 days on one charge. When you are not signing, it can show [your own wallpaper](https://erawlt.github.io/era-user-guide/09-wallpaper.html) or [a book](https://erawlt.github.io/era-user-guide/09-ebook-reader.html).

## 📚 User Guide

Step-by-step pages with pictures: **[erawlt.github.io/era-user-guide](https://erawlt.github.io/era-user-guide/)**

| You want to | Start here |
|---|---|
| Set up a new ERA | [Unbox and charge](https://erawlt.github.io/era-user-guide/01-unbox-and-power-on.html) · [Check that it is genuine](https://erawlt.github.io/era-user-guide/01-authenticity-check.html) · [Create your first wallet](https://erawlt.github.io/era-user-guide/01-create-first-wallet-simplified.html) |
| Move from another wallet | [Restore from seed words](https://erawlt.github.io/era-user-guide/02-restore-from-seed-words.html) · [Restore from Shamir shares](https://erawlt.github.io/era-user-guide/02-restore-from-shamir-shares.html) |
| Update the firmware | [Update over NFC](https://erawlt.github.io/era-user-guide/09-firmware-update.html) |

## 🔁 Verify the Firmware

Firmware releases are reproducible. Each release on the [Releases page](https://github.com/ERAWLT/era-wallet-firmware/releases) carries the signed firmware, the plugins whose source is open, and the SHA-256 hash of each. You can check it in two ways:

- **On your device**: Settings → About Device → System version → Main Firmware shows the hash the device calculates of the firmware it runs. Compare it with the published one, or press SHOW QR and scan the code with the ERA Wallet app or your phone's camera.
- **From the source code**: a script in the repository builds the release in Docker and compares the result, byte for byte, with what ERA released.

The steps are in the [firmware's README](https://github.com/ERAWLT/era-wallet-firmware#check-a-release).

## 📂 Repositories

- 📦 **Main Firmware**: [era-wallet-firmware](https://github.com/ERAWLT/era-wallet-firmware)  
  The device's application, complete in one repository: the user interface, wallet generation, transaction signing and secure key handling, with the drivers, the libraries and the desktop simulator, the record of every release, and the script that checks a release against the source code.

- 📱 **ERA Wallet App**: [ERA-Soft-Wallet](https://github.com/ERAWLT/ERA-Soft-Wallet)  
  The iPhone and Android app: links an ERA by NFC or QR code, prepares the transactions the ERA signs, connects to dApps, updates the device over NFC, and checks that it is genuine.

- 🧩 **SDKs**: [era-connect-sdk](https://github.com/ERAWLT/era-connect-sdk) (TypeScript) and [era-connect-sdk-dart](https://github.com/ERAWLT/era-connect-sdk-dart) (Dart / Flutter)  
  Air-gapped ERA integration for software wallets over animated QR codes: account linking and transaction signing.

- 🎲 **Entropy Assessment**: [ERA-Entropy-Assessment](https://github.com/ERAWLT/ERA-Entropy-Assessment)  
  An evaluation of the device's two hardware entropy sources against NIST SP 800-90B, SP 800-22, AIS-31 and PractRand.

**ERA Lens**, ERA's transaction-parsing engine, and the **passkeys plugin** are closed source. Each ships as a separately signed plugin; the firmware builds without them.

The **bootstrapper** and the **bootloader** are closed for now; their source is published later. [What they do](#%EF%B8%8F-secure-boot-architecture-and-memory-layout).

## 🏗️ Secure Boot Architecture and Memory Layout

ERA Wallet implements a **multi-stage secure boot sequence** that establishes an unbroken chain of trust from power-on to application execution. Built around the STM32H753 MCU—a high-performance Arm® Cortex®-M7 microcontroller with hardware-backed security features—the device is built so that only code signed by ERA runs: each stage verifies the signature of the next before transferring control, and an image that fails the check is not started.

The firmware comprises three distinct components, each residing in protected regions of flash memory:

- 🏁 **Bootstrapper (0x08000000)** — *Root of Trust*  
  The immutable foundation of ERA Wallet's security model. Burned into flash at manufacturing and protected against modification, the Bootstrapper executes first on every power-on. It cryptographically verifies the Bootloader's digital signature using the ATECC608 secure element before transferring execution. Because the Bootstrapper itself cannot be altered, it serves as the device's hardware root of trust.

- 🚀 **Bootloader (Primary: 0x08020000 | Reserve: 0x08040000)** — *Verified by Bootstrapper*  
  Once authenticated by the Bootstrapper, the Bootloader assumes control and performs the same rigorous verification on the Main Firmware. It validates the firmware image signature against trusted public keys stored in the secure element, ensuring that only ERA-signed code proceeds to execution. The dual-slot architecture provides resilience: if the primary Bootloader becomes corrupted or a failed update occurs, the Bootstrapper can fall back to the reserve copy, preventing the device from being bricked. The verification keys are held in the secure element; ERA's signing keys are kept on an offline, secure HSM and used only during signing.

- 🧭 **Main Firmware (0x08060000)** — *Verified by Bootloader*  
  The application layer executes only after passing the Bootloader's signature verification. This is where wallet generation, transaction signing, user interface, and secure key management reside. By the time the Main Firmware runs, two independent verification stages have confirmed its authenticity. Combined with RDP Level 2 flash protection (which prevents external read-out of firmware and secrets), this layered architecture ensures that private keys and sensitive operations remain protected against both software exploits and physical attack vectors.

## 🐞 Issues

Found a bug, a build that does not match, or something unclear in the code? Open an issue. [What an issue must contain and where to open it](https://github.com/ERAWLT/.github/blob/main/CONTRIBUTING.md). We do not accept pull requests to the firmware and the app; the SDKs have rules of their own.

Report a security problem privately, to [security@hwlt.io](mailto:security@hwlt.io), not in an issue.

## 📜 License

ERA's main firmware and the ERA Wallet app are source-available under the **Business Source License 1.1 (BUSL)**, with HWLT FZE as the licensor; each version converts to the GNU General Public License v2.0 or later three years after it is first published. The SDKs are Apache-2.0. Third-party components keep their own licenses: the firmware's are listed in its [THIRD_PARTY_NOTICES](https://github.com/ERAWLT/era-wallet-firmware/blob/main/THIRD_PARTY_NOTICES.md).

## 🌐 Find Us

- 🌐 **Website**: [Browse our website](https://era-wallet.com/)
- 🐦 **Twitter**: [Follow us on Twitter](https://x.com/era_wallet)
- 💼 **LinkedIn**: [Connect with us on LinkedIn](https://www.linkedin.com/company/erahrdwlt/)
- ✈️ **Telegram**: [Join our Telegram channel](https://t.me/erawlt)

---

Join us in shaping the future of secure, transparent cryptocurrency management. Your trust and feedback are invaluable. Together, we will build a safer, more accessible digital economy.
