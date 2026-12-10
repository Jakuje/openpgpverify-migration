# Keyring update from upstream for openconnect

**Status: approved** (jjelen, 2026-12-09)

Failing call: `--keyring=/builddir/new/gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc --signature=/builddir/new/openconnect-9.21.tar.gz.asc --data=/builddir/new/openconnect-9.21.tar.gz`

Phase 1 reason: `sha1-cert`

## gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc

- from: https://keys.openpgp.org/vks/v1/by-fingerprint/BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
- certificates (unchanged): BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
- size: 11026 → 12263 bytes

```
curl -fsSL -o gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc https://keys.openpgp.org/vks/v1/by-fingerprint/BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
```

```diff
--- dist-git/gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc
+++ upstream/gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc
@@ -1,38 +1,9 @@
       Fingerprint: BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
-                   Invalid: No binding signature at time 2026-12-09T09:51:02Z: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance, because SHA1 is not considered secure
+        Key flags: certification, signing
            Subkey: FEBC6502361A4AB69B1E8FB99E4D3FFB166DFD78
-                   Invalid: Policy rejected non-revocation signature (SubkeyBinding) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-                   Invalid: primary key: No binding signature at time 2026-12-09T09:51:02Z, because Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance, because SHA1 is not considered secure
+        Key flags: transport encryption, data-at-rest encryption
            UserID: David Woodhouse <david@woodhou.se>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-           UserID: David Woodhouse <dwmw2@exim.org>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
            UserID: David Woodhouse <dwmw2@infradead.org>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
            UserID: David Woodhouse <dwmw2@kernel.org>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-      Fingerprint: BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
-                   Invalid: No binding signature at time 2026-12-09T09:51:02Z: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance, because SHA1 is not considered secure
-           Subkey: FEBC6502361A4AB69B1E8FB99E4D3FFB166DFD78
-                   Invalid: Policy rejected non-revocation signature (SubkeyBinding) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-                   Invalid: primary key: No binding signature at time 2026-12-09T09:51:02Z, because Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance, because SHA1 is not considered secure
-           UserID: David Woodhouse <david@woodhou.se>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-           UserID: David Woodhouse <dwmw2@exim.org>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-           UserID: David Woodhouse <dwmw2@infradead.org>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-           UserID: David Woodhouse <dwmw2@kernel.org>
-                   Invalid: Policy rejected non-revocation signature (PositiveCertification) requiring second pre-image resistance
-                   because: SHA1 is not considered secure
-self-signatures PositiveCertification: 2011-10-06, 2011-10-07, 2011-11-25
-self-signatures SubkeyBinding: 2011-10-06
+self-signatures PositiveCertification: 2011-10-06, 2011-10-07, 2011-11-25, 2026-12-02
+self-signatures SubkeyBinding: 2011-10-06, 2026-12-02
```

## Verification with the upstream keyring

```
$ sqv ... openconnect-9.21.tar.gz
BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
rc=0
```

