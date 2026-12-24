# Issues

ERA's source code is published so that anyone can read it, build it, and check that the firmware on a
device is built from it. We welcome issues: bug reports, builds that do not match a release, questions
about the code, and suggestions.

**We do not accept pull requests** to the firmware and the app. One is closed without a review. If you know how to fix a
problem, describe the fix in an issue.

## Security problems: not in an issue

Do not report a vulnerability in a public issue. Write to [security@hwlt.io](mailto:security@hwlt.io) with
"Security" in the subject: what the problem is, which version it is in, and how to reproduce it.
For an SDK, its own `SECURITY.md` says how.

## Where to open an issue

| The problem is in | Open it in |
|---|---|
| The device: its screens, wallets, signing, QR codes, NFC, backup cards | [era-wallet-firmware](https://github.com/ERAWLT/era-wallet-firmware/issues) |
| The firmware's source code, its build, its plugins, or the simulator | [era-wallet-firmware](https://github.com/ERAWLT/era-wallet-firmware/issues) |
| The ERA Wallet phone app | [ERA-Soft-Wallet](https://github.com/ERAWLT/ERA-Soft-Wallet/issues) |
| An SDK | The SDK's own repository, by its own rules |

Questions about an order, a delivery or a repair do not belong here: use the contacts on
[era-wallet.com](https://era-wallet.com/).

## What an issue must contain

Search the open and closed issues first. Write in English, one problem per issue, and fill in the form.

**A bug report**

- the version: on the device, Settings → About Device → System version; for the app, its version, the
  phone's model and its system version; for the source code, the tag or the commit;
- the firmware's edition: Multichain or Bitcoin-only;
- the steps that lead to the problem, from a state we can recreate;
- what you expected and what happened instead, with the exact text of any message;
- how often it happens: every time, sometimes, or once;
- for a transaction or a link: the network, and the wallet app on the phone with its version.

**A build that does not match a release**

- the release's tag;
- how you built it: in the Docker image, or with which system, compiler, CMake and Python versions;
- the whole output of `releases/verify.py`; for a build of your own, the output of
  `scripts/firmware_hash.py --compare` for your image and the released file, and your build's
  `build-info.txt`.

**A question or a suggestion**

- the problem you want to solve, before the solution you have in mind;
- for a question about the code: the repository, the file and the line, at which commit.

We look into an issue when it has these details. One that lacks them, repeats an open issue, or cannot
be reproduced from its description may be closed; add what is missing and it can be opened again.

## Never post these

- a recovery phrase, a private key, a PIN, a password or a passphrase: ERA never asks for them, and
  anyone who does is trying to steal from you;
- a photo or the contents of a backup card;
- the device's serial number, or addresses, account keys (xpub) and transactions you want to keep
  private: an issue is public. Reproduce the problem with a test wallet where you can.

Everyone who takes part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
