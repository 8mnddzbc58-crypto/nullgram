# NULLGRAM Foundation

NULLGRAM is an experimental independent fork of [Swiftgram](https://github.com/Swiftgram/Telegram-iOS), itself based on [Telegram-iOS](https://github.com/TelegramMessenger/Telegram-iOS). The base is Swiftgram 13.2.1, commit b460f1d8948e725331b34981cc2a563aeeae97fd. Existing source and functionality are preserved at this stage. No stable IPA has been released.

## Build and verification

- The foundation branch separates build changes from the unmodified upstream master.
- GitHub Actions uses standard ARM64 xcode-27 with Xcode 27.1 and the pinned Bazel 9.2.0 toolchain.
- Preflight runs independently of credentials. Manual workflow dispatch with compile=true enables the candidate build only after separate project configuration.
- Required repository secrets: TELEGRAM_API_ID and TELEGRAM_API_HASH, obtained for this application via the official Telegram developer portal. Never commit signing material or account session data.
- Required repository variables: NULLGRAM_BUNDLE_ID, NULLGRAM_TEAM_ID, NULLGRAM_SG_CONFIG_JSON (authorized independent backend configuration, no credentials).
- The workflow uses the minimal configuration template, correct Swiftgram build target and IPA filename, verifies the archive and bundle ID, and generates SHA-256. It publishes only a temporary Actions artifact, not a public release.
- Apple signing, App Groups, Keychain, APNs, PushKit, CallKit and extension compatibility are not proven. The candidate must be signed with authorized capabilities and tested on a physical iPhone before distribution. GBox alone does not grant missing entitlements.

## Development principles

Preserve Swiftgram's existing features and native interface. Add isolated extensions only after baseline validation. Profile IDs and the existing 500-account local limit require no duplicate implementation. Audio processing stays local. User-directed archiving respects sender privacy and Telegram restrictions; local message annotations are clearly distinguished from originals.

## Attribution and licensing

Original authors' copyright notices and dependency licenses must be preserved. Telegram-iOS is published under GPL v2 or later; verify the licensing/provenance of Swiftgram-specific additions, assets and each distributed dependency before a release. This development fork is not affiliated with Telegram or Swiftgram. No proprietary backend access, signing identity, or paid-service entitlement is claimed.

## Acceptance gates

1. Confirm toolchain, submodule pins, source configuration and disk capacity.
2. Compile a candidate with independent app identity; inspect IPA and entitlements.
3. Sign/install and test startup, account authorization, messages, foreground/background calls, notifications, extensions, and data persistence.
4. Only then begin functional extensions and release preparation.
