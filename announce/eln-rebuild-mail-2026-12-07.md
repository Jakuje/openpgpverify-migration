Subject: openpgpverify: 15 packages need a rawhide build to reach ELN

To: devel@lists.fedoraproject.org
Bcc: the <package>-maintainers@fedoraproject.org aliases below

Hi,

the switch from %gpgverify to %openpgpverify [1] is merged in the
dist-git rawhide branch of the packages below, but none of them has
been built in rawhide since. ELN rebuilds rawhide builds, so ELN still
builds them from the old spec with %gpgverify, which we want to keep
out of RHEL [2].

If you maintain one of them, please do a rawhide build when you get to
it; ELN follows automatically. Nothing changes in the built packages:
the change only affects how %prep verifies the upstream sources, and
the CI scratch builds for rawhide and ELN passed in the PRs.

Merged, but not built in rawhide yet:

  debugedit      mjw, mcermak
  ethtool        robert
  libtdb         simo, abbra, lslebodn, asn, pfilipen, gd, sgallagh
  libusb1        smallorange, jwrdegoede, benzea
  libuv          sgallagh, ignatenkobrain
  llvm22         tbaeder
  logrotate      jamacku, kdudka, vmihalko, lzaoral, svashisht
  lynx           lzaoral, kdudka, jrybar, svashisht
  man-db         nforro, jchaloup
  nano           lzaoral, dwmw2, svashisht, kdudka
  ncurses        mlichvar
  nftables       kevin, psutter
  npth           mjg, cicku
  tpm2-openssl   afreof, dbelyavs
  nmstate        cathay4t, ffmancera, praksany, ... (the last build,
                 by a proven packager, failed on a missing Rust crate,
                 foldhash, unrelated to this change)

Built in rawhide, but not in ELN yet:

  libidn2        robert: rebuilt on 2026-12-06 with the same release
                 (2.3.8-4) as the older ELN build, so ELN may not pick
                 it up; a release bump and a build would.

If you prefer, reply and a proven packager can do the build for you.
The per-package status is in [3].

Thanks,
Jakub

[1] https://fedoraproject.org/wiki/Changes/Sequoia_openpgpverify
[2] https://github.com/fedora-eln/eln/issues/610
[3] https://github.com/Jakuje/openpgpverify-migration/blob/main/reports/eln-2026-12-07.md
