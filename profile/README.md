# 🏛️ About ERA Devices

**ERA** is redefining what a hardware wallet can be—**uncompromising security meets premium design**. Our published firmware source, secure element architecture, and intuitive interface come together in a sleek, credit-card form factor that doesn't ask you to choose between safety and elegance. Manage up to **10 wallets** on a single device, sign transactions air-gapped via QR codes, and rebuild the firmware yourself to check that it is the one ERA ships. No compromises. No blind trust. Just complete control over your digital assets.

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

## 🔁 Verify the Firmware

Every firmware release is reproducible. Each release of [ERA-firmware](https://github.com/ERAWLT/ERA-firmware/releases) carries the signed firmware image and its hash; build the release's tag in the Docker image the repository provides and you get the same firmware image, byte for byte. The steps are in the [ERA-firmware README](https://github.com/ERAWLT/ERA-firmware#verify-a-release).

## 📂 Repositories

- 📦 **Main Firmware**: [ERA-firmware](https://github.com/ERAWLT/ERA-firmware)  
  The primary application logic, user interface, wallet generation, transaction signing, and secure key handling code, with its modules: [ERA-framework](https://github.com/ERAWLT/ERA-framework), [ERA-apps](https://github.com/ERAWLT/ERA-apps), [ERA-crypto](https://github.com/ERAWLT/ERA-crypto), [libse](https://github.com/ERAWLT/libse), [secure_storage](https://github.com/ERAWLT/secure_storage), [ERA-Secret-Key-Protection](https://github.com/ERAWLT/ERA-Secret-Key-Protection), [ERA-BC-UR](https://github.com/ERAWLT/ERA-BC-UR), [EntropyGen](https://github.com/ERAWLT/EntropyGen), [ERA-Wallet-NFC-Backup](https://github.com/ERAWLT/ERA-Wallet-NFC-Backup), [ERA-fw-mailbox](https://github.com/ERAWLT/ERA-fw-mailbox), [ERA-version](https://github.com/ERAWLT/ERA-version).

- 🏁 **Bootstrapper**: [ERA-bootstrapper](https://github.com/ERAWLT/ERA-bootstrapper)  
  A minimal, immutable ROM image that runs at startup. It verifies the bootloader image signature and applies any cryptographically validated bootloader updates before transferring execution to the bootloader. In addition, it performs bootloader recovery from the reserve slot in case of bootloader image corruption.

- ⚙️ **Bootloader (MCUboot-based)**: source published later  
  Responsible for securely verifying the main firmware image signature and updating the main firmware. Ensures that only authenticated and cryptographically signed code can be executed.

- 📱 **ERA Wallet App**: [ERA-SW](https://github.com/ERAWLT/ERA-SW)  
  The iOS and Android app: links an ERA by NFC or QR, prepares the transactions the ERA signs, connects to dApps, updates the device's firmware over NFC, and checks the device's authenticity.

- 🧩 **SDKs**: [era-connect-sdk](https://github.com/ERAWLT/era-connect-sdk) (TypeScript) and [era-connect-sdk-dart](https://github.com/ERAWLT/era-connect-sdk-dart) (Dart / Flutter)  
  Air-gapped ERA integration for software wallets over animated QR codes: account linking and transaction signing.

- 🎲 **Entropy Assessment**: [ERA-Entropy-Assessment](https://github.com/ERAWLT/ERA-Entropy-Assessment)  
  An evaluation of the device's two hardware entropy sources against NIST SP 800-90B, SP 800-22, AIS-31 and PractRand.

**ERA Lens**, ERA's transaction-parsing engine, is closed source. It ships as a separately signed plugin; the firmware builds without it.

## 🏗️ Secure Boot Architecture and Memory Layout

ERA Wallet implements a **multi-stage secure boot sequence** that establishes an unbroken chain of trust from power-on to application execution. Built around the STM32H753 MCU—a high-performance Arm® Cortex®-M7 microcontroller with hardware-backed security features—the device ensures that only cryptographically authenticated code can ever run. Each stage verifies the next before transferring control, making it computationally infeasible for malicious or tampered firmware to execute.

The firmware comprises three distinct components, each residing in protected regions of flash memory:

- 🏁 **Bootstrapper (0x08000000)** — *Root of Trust*  
  The immutable foundation of ERA Wallet's security model. Burned into flash at manufacturing and protected against modification, the Bootstrapper executes first on every power-on. It cryptographically verifies the Bootloader's digital signature using the ATECC608 secure element before transferring execution. Because the Bootstrapper itself cannot be altered, it serves as the device's hardware root of trust.

- 🚀 **Bootloader (Primary: 0x08020000 | Reserve: 0x08040000)** — *Verified by Bootstrapper*  
  Once authenticated by the Bootstrapper, the Bootloader assumes control and performs the same rigorous verification on the Main Firmware. It validates the firmware image signature against trusted public keys stored in the secure element, ensuring that only ERA-signed code proceeds to execution. The dual-slot architecture provides resilience: if the primary Bootloader becomes corrupted or a failed update occurs, the Bootstrapper can fall back to the reserve copy, preventing the device from being bricked. The verification keys are held in the secure element; ERA's signing keys are kept on an offline, secure HSM and used only during signing.

- 🧭 **Main Firmware (0x08060000)** — *Verified by Bootloader*  
  The application layer executes only after passing the Bootloader's signature verification. This is where wallet generation, transaction signing, user interface, and secure key management reside. By the time the Main Firmware runs, two independent verification stages have confirmed its authenticity. Combined with RDP Level 2 flash protection (which prevents external read-out of firmware and secrets), this layered architecture ensures that private keys and sensitive operations remain protected against both software exploits and physical attack vectors.

> 🔐 **Why This Matters:** Each verification stage is cryptographically independent—compromising one layer does not grant access to the next. This defense-in-depth approach mirrors security architectures used in banking HSMs and military-grade systems, adapted for a consumer hardware wallet.

## ✨ Key Features

- 💳 **NFC Card Recovery**:  
  Recover your wallet with single or multiple NFC-based recovery cards. More secure and robust than paper backups, the cards are password-protected, tamper-resistant, and easy to store discreetly.

- **🔐 Multi-Seed Wallet**:  
   Securely manage up to **10 wallets**, each with its own unique seed phrase, all in one device!
  
- 📱 **Air-gapped, seamless Transaction Signing via QR Codes**:  
  Quickly and securely sign transactions without exposing private keys to connected devices. Simply scan a QR code presented on your mobile phone and on ERA Wallet’s e-ink display, verify transaction details, and confirm the signing action.

- 🔍 **Deep Call-Data Parsing to Prevent Blind Signing**:  
   Our advanced library meticulously parses all transaction call-data. Transaction details are clearly displayed on a large, high-contrast **2.7-inch E Ink® screen**. This ensures you have full transparency and control, so you'll never sign a transaction blindly.

- 🔒 **Robust Key Protection**:  
  Sensitive data is always stored securely encrypted, leveraging the on-board ATECC608 secure-element chip. By leveraging a built-in monotonic counter, the secure element effectively resists brute force attacks, ensuring that private keys and critical information never leave the device or fall into unauthorized hands. This fortified, defense-in-depth approach significantly elevates the difficulty of extracting sensitive data, providing robust protection against unauthorized access.

- 🛡️ **Secure Boot and Firmware Verification**:  
  All firmware images, including updates, are cryptographically signed and verified using the secure element chip. The secure boot sequence ensures only authenticated firmware (verified by its image signature) is loaded. With flash memory protected by RDP-2, the device is resilient against attempts to read or tamper with firmware and sensitive data. This continuous chain of trust safeguards the device at every stage.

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

For instructions on building and verifying each component, see its repository's README:

- 📦 **Main Firmware**: [ERA-firmware](https://github.com/ERAWLT/ERA-firmware): build it, reproduce a release, and compare it with the published image.
- 🏁 **Bootstrapper**: [ERA-bootstrapper](https://github.com/ERAWLT/ERA-bootstrapper): build the bootstrapper.
- 📱 **ERA Wallet App**: [ERA-SW](https://github.com/ERAWLT/ERA-SW): build the app.

## 🤝 Contributing

We welcome contributions from the community! Whether you’re a developer, security researcher, or simply passionate about hardware wallets, your input is valuable. Please review our [Code of Conduct](https://github.com/ERAWLT/.github/blob/main/CODE_OF_CONDUCT.md) before submitting issues or pull requests.

## 📜 License

Unless otherwise specified, ERA's firmware and app repositories are source-available under the **Business Source License 1.1 (BUSL)**; each version converts to the GNU General Public License v2.0 or later three years after it is first published. The SDKs are Apache-2.0. Specific license terms are in each repository's LICENSE file.

## 🌐 Find Us

- 🌐 **Website**: [Browse our website](https://era-wallet.com/)
- 🐦 **Twitter**: [Follow us on Twitter](https://x.com/era_wallet)
- 💼 **LinkedIn**: [Connect with us on LinkedIn](https://www.linkedin.com/company/erahrdwlt/)
- ✈️ **Telegram**: [Join our Telegram channel](https://t.me/erawlt)

---

Join us in shaping the future of secure, transparent cryptocurrency management. Your trust and feedback are invaluable. Together, we will build a safer, more accessible digital economy.
