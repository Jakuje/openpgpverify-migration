# Verify source signatures with openpgpverify

This switches the upstream source signature check from `%gpgverify` (GnuPG `gpgv`) to `%openpgpverify` (Sequoia `sqv`), as part of the Fedora 45 Change [Sequoia openpgpverify](https://fedoraproject.org/wiki/Changes/Sequoia_openpgpverify). The macro takes the same options, so the call itself only changes its name.

It follows up on [rhbz#2571586](https://bugzilla.redhat.com/show_bug.cgi?id=2571586): with the SHA-512 self-signatures added to the key on 2026-12-02 and 9.21 re-signed on 2026-12-08 (38104b9), the release now verifies with `sqv` too, once the keyring in dist-git has the updated key. Thank you for fixing the key.

Why `sqv`:

- It is a verifier made for exactly this job: no home directory, trust database or default keyring, so only the keyring in the spec counts.
- It follows the system crypto policy and checks that the signing key was valid and correctly bound when the signature was made.
- It supports the current OpenPGP standard (RFC 9580, including v6 keys and signatures) and post-quantum (ML-DSA) signatures.
- It is the same OpenPGP implementation that rpm uses for package signatures in Fedora.

### Changes

- `%gpgverify` → `%openpgpverify` (1 call; the macro keeps the same form and options)
- added `BuildRequires: openpgpverify`; nothing pulls it into the buildroot implicitly (gpgverify comes in via redhat-rpm-config)
- updated `gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc` to the current copy from keys.openpgp.org, with the command in a comment above `Source2` (see below)
- Release bumped (`3%{?dist}` → `4%{?dist}`) with a changelog entry

### Testing

The current and the changed spec were both run through `rpmbuild -bp` in a clean mock chroot without network access (fedora-rawhide-x86_64, fedora-eln-x86_64). Every call of the verification tool was logged:

| Spec | Verification calls | Result |
|---|---|---|
| current (`%gpgverify`) | 1 | pass |
| this PR (`%openpgpverify`) | 1 | pass |

Tested on 2026-12-10 at dist-git commit `38104b90e17f` with sequoia-sqv 1.6.0-1.fc46.x86_64 (Fedora DEFAULT crypto policy).

**`%prep` stopped right after the signature check:** both specs got an `exit 0` after it, and only the verification tools were installed, not the build dependencies, because the full `%prep` of this package needs more disk than the test machine has. This PR does not change the rest of `%prep`.

### Keyring update

`%openpgpverify` rejected the signature with the keyring in dist-git (SHA-1 key self-signatures), while `%gpgverify` ignores that. The key owner has updated the key since: the copy at https://keys.openpgp.org/vks/v1/by-fingerprint/BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359 has the same fingerprint(s) and verifies the release with sqv. This PR replaces the file with that copy, byte for byte:

```
curl -fsSL -o gpgkey-BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359.asc https://keys.openpgp.org/vks/v1/by-fingerprint/BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359
```

keys.openpgp.org publishes only the user IDs whose address was confirmed there, so `dwmw2@exim.org` is not in the new file; the key itself and the other three user IDs are. The old file also held the certificate twice. If you prefer the full key with all user IDs, `gpg --export --armor BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359` from your own keyring works as well, as long as it has the 2026-12-02 self-signatures.

Fingerprints (unchanged):

- `BE07D9FD54809AB2C4B0FF5F63762CDA67E2F359`

What changed in the certificate (`sq inspect`):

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

This fixes [rhbz#2571586](https://bugzilla.redhat.com/show_bug.cgi?id=2571586).

The keyring change is the first of the two commits, so it can be reviewed or merged on its own.

### Notes

- Rawhide only. Whether to merge it into other branches is up to you; openpgpverify is available in Fedora 43 and later, EPEL 9 and EPEL 10.
- `BuildRequires: gnupg2` is kept: only `%prep` was tested, so it is not checked whether `%check` needs GnuPG.
- Nothing changes in the built packages, so this doesn't need a build right away; the new check runs with your next build.

### Questions

This is one of the PRs for the Change, tracked in [rhbz#2523619](https://bugzilla.redhat.com/show_bug.cgi?id=2523619). If something doesn't fit this package, please comment here; I'll update the PR or close it. The scripts that prepared it are at https://github.com/Jakuje/openpgpverify-migration.
