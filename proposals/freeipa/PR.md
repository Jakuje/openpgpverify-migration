# Verify source signatures with openpgpverify

This switches the upstream source signature check from `%gpgverify` (GnuPG `gpgv`) to `%openpgpverify` (Sequoia `sqv`), as part of the Fedora 45 Change [Sequoia openpgpverify](https://fedoraproject.org/wiki/Changes/Sequoia_openpgpverify). The macro takes the same options, so the call itself only changes its name.

This redoes [PR #38](https://src.fedoraproject.org/rpms/freeipa/pull-request/38), which the 4.13.7 update reverted to `%gpgverify`. The 4.13.7 signature itself is fine: it was made on 2026-12-01 by the release subkey `D756764D4D7E297C6DAD117269876F72A6E2D34F`, with SHA-512. The keyring in dist-git is an older copy of the FreeIPA release key, in which that subkey expired on 2026-07-27. Upstream extended the subkey to 2028-08-11 on 2026-08-12, before signing 4.13.7, but that never reached the keyring here. `sqv` checks that the subkey was valid when the release was signed, so it rejected the old copy; `gpgv` ignores the expiry. Nothing needs to change upstream; the first commit refreshes the keyring.

Why `sqv`:

- It is a verifier made for exactly this job: no home directory, trust database or default keyring, so only the keyring in the spec counts.
- It follows the system crypto policy and checks that the signing key was valid and correctly bound when the signature was made.
- It supports the current OpenPGP standard (RFC 9580, including v6 keys and signatures) and post-quantum (ML-DSA) signatures.
- It is the same OpenPGP implementation that rpm uses for package signatures in Fedora.

### Changes

- `%gpgverify` → `%openpgpverify` (1 call; the macro keeps the same form and options)
- added `BuildRequires: openpgpverify`; nothing pulls it into the buildroot implicitly (gpgverify comes in via redhat-rpm-config)
- refreshed keyring `gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc` with the current key from keys.openpgp.org (see below); the spec is unchanged in that commit
- Release bumped (`2%{?rc_version:.%rc_version}%{?dist}` → `2%{?rc_version:.%rc_version}%{?dist}.1`) with a changelog entry

### Testing

The current and the changed spec were both run through `rpmbuild -bp` in a clean mock chroot without network access (fedora-rawhide-x86_64, fedora-eln-x86_64). Every call of the verification tool was logged:

| Spec | Verification calls | Result |
|---|---|---|
| current (`%gpgverify`) | 1 | pass |
| this PR (`%openpgpverify`) | 1 | pass |

Tested on 2026-12-04 at dist-git commit `6008e2e846ed` with sequoia-sqv 1.5.0-3.fc46.x86_64 (Fedora DEFAULT crypto policy).

**`%prep` stopped right after the signature check:** both specs got an `exit 0` after it, and only the verification tools were installed, not the build dependencies, because the full `%prep` of this package needs more disk than the test machine has. This PR does not change the rest of `%prep`.

### Keyring update

`%openpgpverify` rejected the signature with the keyring in dist-git (verification fails), while `%gpgverify` ignores that. Upstream does not publish the key as a file; its [release verification instructions](https://www.freeipa.org/page/Verify_Release_Signature) say to fetch it from keys.openpgp.org, and to refresh it regularly. The comment above `Source2` does the same. The keyring in this PR was made with these commands:

```
curl -fsSL -o key.asc https://keys.openpgp.org/vks/v1/by-fingerprint/0E63D716D76AC080A4A33513F40800B6298EB963
sq keyring merge --output gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc.new key.asc
mv gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc.new gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc
rm -f key.asc
```

The commands in the spec comment (`gpg --keyserver keys.openpgp.org --receive-keys`, then `--export-options export-minimal`) give a smaller file with the same current subkeys, which verifies 4.13.7 with `sqv` too, so the comment is left as it is.

Fingerprints (unchanged):

- `0E63D716D76AC080A4A33513F40800B6298EB963`

What changed in the certificate (`sq inspect`):

```diff
--- dist-git/gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc
+++ upstream/gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc
@@ -1,12 +1,12 @@
       Fingerprint: 0E63D716D76AC080A4A33513F40800B6298EB963
         Key flags: certification, signing
            Subkey: 0216E7785DA8FBDBA3BE4455F1534840C10B3F55
-                   Invalid: The subkey is not live: Expired on 2025-07-20T08:31:19Z
-  Expiration time: 2025-07-20 08:31:19 UTC (creation time + 7years 7months 20days 22h 47m 36s)
+                   Invalid: The subkey is not live: Expired on 2024-08-17T11:29:24Z
+  Expiration time: 2024-08-17 11:29:24 UTC (creation time + 6years 8months 18days 21h 12m 5s)
         Key flags: signing
            Subkey: 2FCF2D59D8BEDD88B560EEBF40F7749C4F2FDEED
-                   Invalid: The subkey is not live: Expired on 2025-07-20T08:31:19Z
-  Expiration time: 2025-07-20 08:31:19 UTC (creation time + 7years 7months 20days 22h 48m 40s)
+                   Invalid: The subkey is not live: Expired on 2026-08-13T06:12:36Z
+  Expiration time: 2026-08-13 06:12:36 UTC (creation time + 8years 8months 14days 3h 56m 21s)
         Key flags: signing
            Subkey: 40EBA7527157295ACF0BB39E25CAE2E6E06068E8
                    Invalid: The subkey is not live: Expired on 2025-07-20T08:31:19Z
@@ -17,17 +17,26 @@
   Expiration time: 2025-07-20 08:31:19 UTC (creation time + 7years 7months 20days 22h 49m 49s)
         Key flags: signing
            Subkey: 840A1D1C7F3EC4B2FE5304354719E2B8ABBF621A
-                   Invalid: The subkey is not live: Expired on 2025-07-20T08:31:19Z
-  Expiration time: 2025-07-20 08:31:19 UTC (creation time + 7years 7months 20days 22h 50m 31s)
+                   Invalid: The subkey is not live: Expired on 2024-08-17T11:29:24Z
+  Expiration time: 2024-08-17 11:29:24 UTC (creation time + 6years 8months 18days 21h 15m)
+        Key flags: signing
+           Subkey: 843FD358A4C11E04D4C03DD2E6F5A72863B29706
+  Expiration time: 2029-08-15 11:24:29 UTC (creation time + 4years 11months 29days 3h 50m 24s)
+        Key flags: signing
+           Subkey: 903EF25DC45A48DF902EE417EAF1EBFAB0A0A9F4
+  Expiration time: 2028-08-11 06:10:05 UTC (creation time + 1year 11months 29days 21h 50m 24s)
+        Key flags: signing
+           Subkey: A65BE65C4947EA738F5E3A947FA762F9AD38402C
+                   Invalid: The subkey is not live: Expired on 2021-07-22T08:26:07Z
+  Expiration time: 2021-07-22 08:26:07 UTC (creation time + 3years 7months 22days 22h 44m 1s)
         Key flags: signing
            Subkey: D756764D4D7E297C6DAD117269876F72A6E2D34F
-                   Invalid: The subkey is not live: Expired on 2026-07-27T16:41:15Z
-  Expiration time: 2026-07-27 16:41:15 UTC (creation time + 4years 11months 29days 3h 50m 24s)
+  Expiration time: 2028-08-11 06:09:41 UTC (creation time + 7years 13days 19h 28m 26s)
         Key flags: signing
            Subkey: FAF42668FC4263CD83C365149F853DF24BC2DFE1
-                   Invalid: The subkey is not live: Expired on 2026-07-27T16:39:45Z
-  Expiration time: 2026-07-27 16:39:45 UTC (creation time + 4years 11months 29days 3h 50m 24s)
+                   Invalid: The subkey is not live: Expired on 2022-12-03T10:16:20Z
+  Expiration time: 2022-12-03 10:16:20 UTC (creation time + 1year 4months 5days 17h 22m 11s)
         Key flags: signing
            UserID: FreeIPA Releases <releases@mg.freeipa.org>
 self-signatures PositiveCertification: 2021-07-20
-self-signatures SubkeyBinding: 2021-07-21, 2021-07-28
+self-signatures SubkeyBinding: 2017-11-28, 2021-07-21, 2021-07-28, 2022-12-02, 2024-08-16, 2025-09-22, 2026-08-12
```

The keyring change is the first of the two commits, so it can be reviewed or merged on its own.

### Notes

- Rawhide only. Whether to merge it into other branches is up to you; openpgpverify is available in Fedora 43 and later, EPEL 9 and EPEL 10.
- `BuildRequires: gnupg2` is kept.
- Nothing changes in the built packages, so this doesn't need a build right away; the new check runs with your next build.

### Questions

This is one of the PRs for the Change, tracked in [rhbz#2523619](https://bugzilla.redhat.com/show_bug.cgi?id=2523619). If something doesn't fit this package, please comment here; I'll update the PR or close it. The scripts that prepared it are at https://github.com/Jakuje/openpgpverify-migration.
