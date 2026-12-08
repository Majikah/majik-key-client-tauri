# Security Policy

This package is a TypeScript command facade over a native Rust Majik Key client. It does not
implement key derivation, encryption, decryption, or private-key storage. Those operations and
the unlocked-key cache remain inside the Rust Tauri plugin.

## Reporting a vulnerability

Please do not open a public GitHub issue for security vulnerabilities. Report privately through
[GitHub Private Vulnerability Reporting](https://github.com/Majikah/majik-key-client-tauri/security)
or email [business@majikah.solutions](mailto:business@majikah.solutions) with `SECURITY` in the
subject line.

Include the affected package/plugin versions, impact, and reproducible steps. Do not include
real mnemonics, passphrases, private keys, or unredacted MJKKEY files in a report.

## Security boundary

- The facade sends user-entered mnemonics and passphrases to the trusted Rust plugin only as
  operation inputs. JavaScript strings cannot be reliably zeroized; keep their lifetime short
  and do not log or persist them.
- Registry inventory returns algorithm identifiers, public metadata and public keys only.
  The facade deliberately does not expose Rust keypair handles or plaintext private-key bytes.
- MJKKEY import/export is the portable account-transfer mechanism. The returned file bytes
  contain the encrypted account container; exporting locks and persists the source account,
  while importing leaves the restored account locked.
- Keystore JSON export returns encrypted-at-rest account records. Treat both those records and
  MJKKEY containers as sensitive backup artifacts and protect them from unauthorized access.
- Account locking is performed in Rust. Use `lockAccount` / `lockAllAccounts` according to
  application policy and enable `lockOnDispose` where appropriate. The host should also lock
  accounts during its own shutdown and security-sensitive lifecycle transitions.
- Tauri capabilities and the host application's command permissions define which webviews may
  invoke the native plugin. Grant only the commands needed by each application surface.

## Limitations

This facade does not create an OS-level sandbox around Tauri commands. A compromised webview
that is authorized to invoke a command can exercise that command with the host process's
permissions. The JavaScript layer also cannot guarantee memory erasure of user-entered strings.
The cryptographic primitives are implemented by the underlying Rust crates; this wrapper is
not an independent cryptographic implementation or security audit.

Only the latest published package release is expected to receive security updates. Keep the
Tauri plugin, Rust client and this TypeScript facade on compatible releases.
