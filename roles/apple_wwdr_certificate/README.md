# apple_wwdr_certificate

Installs Apple's [Worldwide Developer Relations G3 intermediate certificate](https://www.apple.com/certificateauthority/) in the System keychain. It issued the Apple Distribution certificate that signs our iOS builds, and `codesign` needs it to build the certificate chain.

The deploy playbook runs this role for hosts in the [`github_runners`](../../README.md#magic-groups) group. There's nothing to set.

fastlane installs the same certificate, but only in CI's temporary keychain. The runners override `HOME`, and macOS's trust service doesn't look in that keychain, so signing failed with:

```
Warning: unable to build chain to self-signed root for signer "Apple Distribution: ..."
errSecInternalComponent
```

## What it does

1. Looks for the certificate in the keychain by its SHA-256, and stops if it's there.
2. Copies `files/AppleWWDRCAG3.cer` to the host and adds it with `security add-certificates`. This doesn't change any trust settings.

## Variables

| Variable | Default | Description |
|---|---|---|
| `apple_wwdr_certificate_file` | `AppleWWDRCAG3.cer` | Certificate under `files/` |
| `apple_wwdr_certificate_sha256` | _(the shipped certificate's)_ | SHA-256 used to find it in the keychain |
| `apple_wwdr_certificate_keychain` | `/Library/Keychains/System.keychain` | Keychain to install it in |

The certificate expires on 2030-02-20. If Apple reissues your signing certificate under another intermediate, replace the file and its SHA-256.
