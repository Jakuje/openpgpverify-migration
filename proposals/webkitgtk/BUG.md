Product: Fedora
Component: webkitgtk
Version: rawhide
Blocks: 2569052
Summary: webkitgtk: source signature does not verify with openpgpverify (release key of Adrián Pérez de Castro is DSA-1024)

---

As part of the Fedora 45 Change [Sequoia openpgpverify](https://fedoraproject.org/wiki/Changes/Sequoia_openpgpverify), `%gpgverify` (GnuPG) is being replaced by `%openpgpverify` (Sequoia `sqv`). webkitgtk was switched in [PR #19](https://src.fedoraproject.org/rpms/webkitgtk/pull-request/19), and 2.54.2 and 2.54.3 verified fine with it: they were signed by Carlos García Campos (RSA 4096, `013A0127AC9C65B34FFA62526C1009B693975393`). 2.54.5 is signed by the other release key listed on https://webkitgtk.org/verifying.html, Adrián Pérez de Castro's `5AA3BC334FD7E3369E7C77B291C559DBE4C9123B`, a DSA-1024 key from 2008, which `sqv` rejects; so the 2.54.5 update went back to `%gpgverify`, which was the right call for now.

Failing check (dist-git commit `9ffeee680fa8`):

```
%openpgpverify --keyring=webkitgtk-keys.gpg --signature=webkitgtk-2.54.5.tar.xz.asc --data=webkitgtk-2.54.5.tar.xz
```

```
Signing key on 5AA3BC334FD7E3369E7C77B291C559DBE4C9123B is not bound:
           Policy rejected asymmetric algorithm
  because: DSA1024 is not considered secure
0 of 1 signatures are valid (threshold is: 1).
openpgpverify: Signature verification failed.
```

### Why

The crypto policy rejects DSA keys, so `sqv` does not accept any signature made with this key, whatever hash it uses (the 2.54.5 signature itself is SHA-256). Neither a new release signature nor new self-signatures with this key will help. The same key is on keys.openpgp.org, keyserver.ubuntu.com and in WKD (perezdecastro.org); there is no newer key from Adrián published anywhere.

### What can be done

- Ask upstream (Adrián) to create a new key (for example Ed25519 or RSA 3072+), publish it, list it on webkitgtk.org/verifying.html and sign future releases with it. Then the keyring gets the new key and the package can go back to `%openpgpverify`.
- Until then `%gpgverify` has to stay, since releases are signed by either of the two keys.

Once a new key is available, the change is the same as in PR #19: `%{gpgverify}` → `%{openpgpverify}`, `BuildRequires: openpgpverify`, and the new key added to `webkitgtk-keys.gpg`. I'm happy to send the PR.

(The check was run with scripts from https://github.com/Jakuje/openpgpverify-migration.)
