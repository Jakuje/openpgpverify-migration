# Keyring refresh for freeipa

**Status: superseded** by [the keys.openpgp.org copy](../keyring-upstream/freeipa.md) (2026-12-04)

Failing call: `--keyring=/builddir/new/gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc --signature=/builddir/new/freeipa-4.13.7.tar.gz.asc --data=/builddir/new/freeipa-4.13.7.tar.gz`

Phase 1 reason: `expired`

## gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc

- certificates: 0E63D716D76AC080A4A33513F40800B6298EB963
- found via: hkps://keys.openpgp.org, hkps://keyserver.ubuntu.com, hkps://sks.pod01.fleetstreetops.com
- size: 17479 → 46093 bytes

Commands (run in a copy of dist-git):

```
sq --home=none network keyserver search 0E63D716D76AC080A4A33513F40800B6298EB963 --output gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc --overwrite
```

```diff
--- dist-git/gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc
+++ refreshed/gpgkey-0E63D716D76AC080A4A33513F40800B6298EB963.asc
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
@@ -17,17 +17,29 @@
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
+           UserID: FreeIPA Master Signing Key
            UserID: FreeIPA Releases <releases@mg.freeipa.org>
-self-signatures PositiveCertification: 2021-07-20
-self-signatures SubkeyBinding: 2021-07-21, 2021-07-28
+self-signatures PositiveCertification: 2017-11-28, 2021-07-20
+self-signatures SubkeyBinding: 2017-11-28, 2021-07-21, 2021-07-28, 2022-12-02, 2024-08-16, 2025-09-22, 2026-08-12
+third-party GenericCertification: 1
+third-party PositiveCertification: 1
```

## Verification with the refreshed keyring

```
$ sqv ... freeipa-4.13.7.tar.gz
0E63D716D76AC080A4A33513F40800B6298EB963
rc=0
```

