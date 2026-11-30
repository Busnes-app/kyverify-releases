# kyverify-releases

Signed release manifests for **Zentri Verify** (KyVerify), the browser extension that checks Ky web app code against signed releases.

- The extension fetches manifests from this repository and verifies them itself: a hybrid signature (ML-DSA-65 + Ed25519) and a Sigsum inclusion proof. **Don't trust anything here unless the extension verified it.**
- No code runs from this repository, and it hosts nothing but signed files.
- Releases are signed offline with the owner's release key. Nothing in this repository can sign a release.

Source and spec: [Busnes-app/kyverify](https://github.com/Busnes-app/kyverify).
