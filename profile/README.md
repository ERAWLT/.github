# 🏛️ About ERA Devices

**The wallet you never outgrow.**

People grow in crypto, and their wallets don't grow with them. You start with something simple. Then you hold more, use more networks or want better backups, and you have to move to another tool and learn it all again. We think a wallet should adapt to you, not the other way round.

So we built ERA: a hardware wallet the size of a bank card, and an app to go with it. **Simple by default. Powerful when you need it.** Start with one wallet and a recovery card. When you need more, it is already on the same device: up to **18 wallets**, Shamir backups, passphrases, Bitcoin multisig, many networks or Bitcoin only, and passkeys for your other accounts.

And you can check what we do. You see what you sign on the device's own screen, and approve it by QR code or with a tap of your phone. We publish the firmware's source code, so you can rebuild a release and see that it is the one we ship.

Our mission is to make digital ownership simple, secure and accessible for everyone.

---

# 🏦 ERA Wallet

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

## 📝 Overview

ERA Wallet introduces a new generation of crypto asset management. By utilizing a secure microcontroller with robust bootloaders and secure elements, ERA Wallet ensures that private keys remain isolated from network-connected environments while maintaining a user-friendly interface. Equipped with a large, high-contrast e-ink display with a bright backlight, simple touch controls, and advanced security mechanisms, ERA Wallet provides peace of mind for both novice users and seasoned crypto enthusiasts.

It works with our own [ERA Wallet app](https://app.era-wallet.com/) and with the software wallets you already use. The [User Guide](https://erawlt.github.io/era-user-guide/) shows how, step by step.

## 🔁 Verify the Firmware

Firmware releases are reproducible. Each release on the [Releases page](https://github.com/ERAWLT/era-wallet-firmware/releases) carries the signed firmware, the plugins whose source is open, and the SHA-256 hash of each. You can check it in two ways:

- **On your device**: Settings → About Device → System version → Main Firmware shows the hash the device calculates of the firmware it runs. Compare it with the published one, or press SHOW QR and scan the code with the ERA Wallet app or your phone's camera.
- **From the source code**: a script in the repository builds the release in Docker and compares the result, byte for byte, with what ERA released.

The steps are in the [firmware's README](https://github.com/ERAWLT/era-wallet-firmware#check-a-release).

## 📂 Repositories

- 📦 **Main Firmware**: [era-wallet-firmware](https://github.com/ERAWLT/era-wallet-firmware)  
  The device's application, complete in one repository: the user interface, wallet generation, transaction signing and secure key handling, with the drivers, the libraries and the desktop simulator, the record of every release, and the script that checks a release against the source code.

- 🏁 **Bootstrapper**: closed for now, its source is published later  
  A minimal, immutable ROM image that runs at startup. It verifies the bootloader image signature and applies any cryptographically validated bootloader updates before transferring execution to the bootloader. In addition, it performs bootloader recovery from the reserve slot in case of bootloader image corruption.

- ⚙️ **Bootloader (MCUboot-based)**: closed for now, its source is published later  
  Responsible for securely verifying the main firmware image signature and updating the main firmware. Ensures that only authenticated and cryptographically signed code can be executed.

- 📱 **ERA Wallet App**: [ERA-Soft-Wallet](https://github.com/ERAWLT/ERA-Soft-Wallet)  
  The iOS and Android app: links an ERA by NFC or QR, prepares the transactions the ERA signs, connects to dApps, updates the device's firmware over NFC, and checks the device's authenticity.

- 🧩 **SDKs**: [era-connect-sdk](https://github.com/ERAWLT/era-connect-sdk) (TypeScript) and [era-connect-sdk-dart](https://github.com/ERAWLT/era-connect-sdk-dart) (Dart / Flutter)  
  Air-gapped ERA integration for software wallets over animated QR codes: account linking and transaction signing.

- 🎲 **Entropy Assessment**: [ERA-Entropy-Assessment](https://github.com/ERAWLT/ERA-Entropy-Assessment)  
  An evaluation of the device's two hardware entropy sources against NIST SP 800-90B, SP 800-22, AIS-31 and PractRand.

**ERA Lens**, ERA's transaction-parsing engine, and the **passkeys plugin** are closed source. Each ships as a separately signed plugin; the firmware builds without them.

## 🏗️ Secure Boot Architecture and Memory Layout

ERA Wallet implements a **multi-stage secure boot sequence** that establishes an unbroken chain of trust from power-on to application execution. Built around the STM32H753 MCU—a high-performance Arm® Cortex®-M7 microcontroller with hardware-backed security features—the device is built so that only code signed by ERA runs: each stage verifies the signature of the next before transferring control, and an image that fails the check is not started.

The firmware comprises three distinct components, each residing in protected regions of flash memory:

- 🏁 **Bootstrapper (0x08000000)** — *Root of Trust*  
  The immutable foundation of ERA Wallet's security model. Burned into flash at manufacturing and protected against modification, the Bootstrapper executes first on every power-on. It cryptographically verifies the Bootloader's digital signature using the ATECC608 secure element before transferring execution. Because the Bootstrapper itself cannot be altered, it serves as the device's hardware root of trust.

- 🚀 **Bootloader (Primary: 0x08020000 | Reserve: 0x08040000)** — *Verified by Bootstrapper*  
  Once authenticated by the Bootstrapper, the Bootloader assumes control and performs the same rigorous verification on the Main Firmware. It validates the firmware image signature against trusted public keys stored in the secure element, ensuring that only ERA-signed code proceeds to execution. The dual-slot architecture provides resilience: if the primary Bootloader becomes corrupted or a failed update occurs, the Bootstrapper can fall back to the reserve copy, preventing the device from being bricked. The verification keys are held in the secure element; ERA's signing keys are kept on an offline, secure HSM and used only during signing.

- 🧭 **Main Firmware (0x08060000)** — *Verified by Bootloader*  
  The application layer executes only after passing the Bootloader's signature verification. This is where wallet generation, transaction signing, user interface, and secure key management reside. By the time the Main Firmware runs, two independent verification stages have confirmed its authenticity. Combined with RDP Level 2 flash protection (which prevents external read-out of firmware and secrets), this layered architecture ensures that private keys and sensitive operations remain protected against both software exploits and physical attack vectors.

> 🔐 **Why This Matters:** every stage checks the signature of the next before it runs it, starting from a bootstrapper that cannot be altered after production, so a modified bootloader or firmware is refused rather than started.

## ✨ Key Features

- 🔍 **ERA Lens: Deep Call-Data Parsing Against Blind Signing**:  
  The device itself decodes the transaction, offline, and shows the action, the amounts and the recipient on a large, high-contrast **2.7-inch E Ink® screen**. It marks what deserves a second look, such as an unlimited approval, and warns you before you sign when it cannot read all of it. [Guide](https://erawlt.github.io/era-user-guide/06-warnings-explained.html)

- ✍️ **Transaction Signing via QR Codes or NFC**:  
  Sign air-gapped with QR codes: the camera reads the request from your phone or computer, and the screen shows the signature. Or use **Tap Sign** with the ERA Wallet app and hold your phone to the device instead. Either way you check and approve on the device, and your private keys never leave it. Signing over NFC is off until you turn it on. [Guide](https://erawlt.github.io/era-user-guide/06-sign-overview.html)

- 📱 **ERA Wallet App**:  
  Our own software wallet for iPhone and Android shows your balances, prepares transactions, connects to dApps and updates the device over NFC. The device also works with MetaMask, Rabby, OKX, Bitget, Sparrow, BlueWallet, Nunchuk, Solflare, Keplr, Tonkeeper and more. [Guide](https://erawlt.github.io/era-user-guide/05-linking-overview.html)

- 👛 **Multi-Seed Wallet**:  
  Securely manage up to **18 wallets**, each with its own unique seed phrase, all in one device: 10 in the main space and 8 in the Hidden Space. [Guide](https://erawlt.github.io/era-user-guide/02-add-another-wallet.html)

- 💳 **NFC Card Recovery**:  
  Recover your wallet with single or multiple NFC-based recovery cards. More secure and robust than paper backups, the cards are password-protected and easy to store discreetly. Seed words on paper and Shamir shares are supported too. [Guide](https://erawlt.github.io/era-user-guide/04-backup-overview.html)

- 🗝️ **Hidden Space**:  
  A second space on the same device, with its own PIN and its own wallets, 2FA codes and passkeys. You open it from the lock screen. [Guide](https://erawlt.github.io/era-user-guide/09-hidden-space.html)

- 📖 **Address Book**:  
  Save the addresses you use under a name. When you sign, the device shows the name, and warns you when an address is blocked or only looks like a saved one. [Guide](https://erawlt.github.io/era-user-guide/03-address-book.html)

- 🔐 **Two-Factor Authentication (2FA)**:  
  Keep the second factor of your online accounts on the ERA: authenticator codes (TOTP), and passkeys (FIDO2) that sign you in when you hold your phone to the device. [Guide](https://erawlt.github.io/era-user-guide/08-2fa-overview.html)

- 🌐 **Many Networks, or Bitcoin Only**:  
  Bitcoin with multisig, Ethereum and EVM networks, Solana, TRON, XRP, Cardano, TON (GRAM), Sui, Cosmos networks, Litecoin, Dogecoin, Dash and Bitcoin Cash. There is also a Bitcoin-only firmware, without the other networks and 2FA. [Guide](https://erawlt.github.io/era-user-guide/03-supported-chains.html)

- 🔒 **Robust Key Protection**:  
  Sensitive data is always stored securely encrypted, leveraging the on-board ATECC608 secure element. By leveraging a built-in monotonic counter, the secure element effectively resists brute force attacks, ensuring that private keys and critical information never leave the device or fall into unauthorized hands. This fortified, defense-in-depth approach significantly elevates the difficulty of extracting sensitive data, providing robust protection against unauthorized access.

- 🛡️ **Secure Boot and Firmware Verification**:  
  All firmware images, including updates, are cryptographically signed and verified using the secure element. The secure boot sequence ensures only authenticated firmware (verified by its image signature) is loaded. With flash memory protected by RDP-2, the device is resilient against attempts to read or tamper with firmware and sensitive data. This continuous chain of trust safeguards the device at every stage.

- 🎲 **True Randomness for Key Generation**:  
  Private keys are generated using multiple entropy sources, including a robust hardware RNG, user-interactive touchpad inputs, accelerometer data, and data from the camera. This layered entropy approach, which the user has full control over, ensures maximally unpredictable seed generation.

- 💳 **Sleek, Slim Form Factor at 5.5mm thick**:  
  ERA Wallet’s design is inspired by a bank card profile. Compact and lightweight, it’s easy to carry and store securely.

- 💦 **Water Resistance - IP67 waterproof rating for ultimate durability**:  
  ERA Wallet is designed to be water-resistant, providing protection against accidental spills, splashes, or even light rain. You can confidently carry your wallet in various environments without worrying about damage from water exposure, ensuring your funds remain secure in unpredictable situations.

- 🔋 **Long Battery Life**:  
  Efficient power management and low-consumption components enable extended battery life of up to 180 days. This ensures that your hardware wallet is ready whenever you need it, even after months in storage.

- 📡 **Wireless Charging**:  
  ERA Wallet supports wireless charging for hassle-free power management. Simply place the device on any compatible charging pad to recharge. This eliminates the need for cables, enhancing convenience and ensuring the device is always ready for use, even on the go.

## 🚀 Getting Started

- 📚 **Using your ERA**: the [User Guide](https://erawlt.github.io/era-user-guide/) takes you from [unboxing](https://erawlt.github.io/era-user-guide/01-unbox-and-power-on.html) and your [first wallet](https://erawlt.github.io/era-user-guide/01-create-first-wallet-simplified.html) to signing, backups and [updates](https://erawlt.github.io/era-user-guide/09-firmware-update.html).

For instructions on building and verifying each component, see its repository's README:

- 📦 **Main Firmware**: [era-wallet-firmware](https://github.com/ERAWLT/era-wallet-firmware): check a release, build the firmware, run the simulator.
- 📱 **ERA Wallet App**: [ERA-Soft-Wallet](https://github.com/ERAWLT/ERA-Soft-Wallet): the app's source code. To install the app, go to [app.era-wallet.com](https://app.era-wallet.com/).
- 🧩 **Your own wallet or dApp**: the [developer guide](https://erawlt.github.io/era-user-guide/10-dev-overview.html) and the SDKs above.

## 🐞 Issues

Found a bug, a build that does not match, or something unclear in the code? Open an issue. [What an issue must contain and where to open it](https://github.com/ERAWLT/.github/blob/main/CONTRIBUTING.md). We do not accept pull requests to the firmware and the app; the SDKs have rules of their own.

Report a security problem privately, to [security@hwlt.io](mailto:security@hwlt.io), not in an issue.

## 📜 License

Unless otherwise specified, ERA's firmware and app repositories are source-available under the **Business Source License 1.1 (BUSL)**, with HWLT FZE as the licensor; each version converts to the GNU General Public License v2.0 or later three years after it is first published. The SDKs are Apache-2.0. Third-party components keep their own licenses: the firmware's are listed in its [THIRD_PARTY_NOTICES](https://github.com/ERAWLT/era-wallet-firmware/blob/main/THIRD_PARTY_NOTICES.md).

## 🌐 Find Us

- 🌐 **Website**: [Browse our website](https://era-wallet.com/)
- 🐦 **Twitter**: [Follow us on Twitter](https://x.com/era_wallet)
- 💼 **LinkedIn**: [Connect with us on LinkedIn](https://www.linkedin.com/company/erahrdwlt/)
- ✈️ **Telegram**: [Join our Telegram channel](https://t.me/erawlt)

---

Join us in shaping the future of secure, transparent cryptocurrency management. Your trust and feedback are invaluable. Together, we will build a safer, more accessible digital economy.
