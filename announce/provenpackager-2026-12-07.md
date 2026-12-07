# openpgpverify: what a proven packager can do (2026-12-07)

Generated from the Pagure API, a fetch of each PR against the current rawhide branch, and Koji. "Fast-forward" means rawhide has not changed since the PR was made, so what CI built is exactly what gets merged. A "response" is a comment by someone other than the PR author.

## 1. ELN: merged, but not built (21)

The change is in rawhide dist-git, but the latest rawhide build is older, so ELN still has the old spec. A rawhide `fedpkg build` is all they need; ELN follows automatically.

| Package | Latest rawhide build | Built by |
|---|---|---|
| checkpolicy (SELinux; plautrba planned rebuilds) | checkpolicy-3.11-2.fc45 | releng |
| debugedit | debugedit-5.4-1.fc46 | mjw |
| ethtool | ethtool-7.2-1.fc46 | robert |
| libselinux (SELinux; plautrba planned rebuilds) | libselinux-3.11-5.fc46 | plautrba |
| libsemanage (SELinux; plautrba planned rebuilds) | libsemanage-3.11-4.fc46 | plautrba |
| libsepol (SELinux; plautrba planned rebuilds) | libsepol-3.11-2.fc45 | releng |
| libtdb | libtdb-1.4.15-4.fc45 | ksurma |
| libusb1 | libusb1-1.0.30-2.fc45 | releng |
| libuv | libuv-1.52.1-2.fc45 | sgallagh |
| llvm22 | llvm22-22.1.8-3.fc46 | zbyszek |
| logrotate | logrotate-3.22.0-6.fc45 | releng |
| lynx | lynx-2.9.3-4.fc45 | releng |
| man-db | man-db-2.13.1-4.fc45 | releng |
| mcstrans (SELinux; plautrba planned rebuilds) | mcstrans-3.11-2.fc45 | releng |
| nano | nano-9.3-1.fc46 | lzaoral |
| ncurses | ncurses-6.6-3.fc45 | releng |
| nftables | nftables-1.1.6-4.fc45 | releng |
| nmstate (the build fails: Rust crate `foldhash` missing, unrelated) | nmstate-2.2.62-1.fc46 | praksany |
| npth | npth-1.8-5.fc45 | releng |
| policycoreutils (SELinux; plautrba planned rebuilds) | policycoreutils-3.11-2.fc45 | releng |
| tpm2-openssl | tpm2-openssl-1.3.0-3.fc45 | releng |

Built in rawhide, not in ELN yet:

- libchewing, libxcrypt: their ELN builds fail on ppc64le (segfaults in rustc and in test binaries), unrelated to the change.
- libidn2: rebuilt in rawhide on 2026-12-06 with the same release (2.3.8-4) as the older ELN build, so ELN may not pick it up without a release bump.

## 2. ELN: open PRs

- [apache-commons-net#7](https://src.fedoraproject.org/rpms/apache-commons-net/pull-request/7) (jonny, mkoncek, mizdebsk), opened 2026-11-24: fast-forward, no response
- [e2fsprogs#12](https://src.fedoraproject.org/rpms/e2fsprogs/pull-request/12) (sandeen, kzak, preichl), opened 2026-11-24: fast-forward, no response
- [nginx#26](https://src.fedoraproject.org/rpms/nginx/pull-request/26) (heffer, luhliarik, jorton), opened 2026-11-20: fast-forward, no response
- [bzip2#10](https://src.fedoraproject.org/rpms/bzip2/pull-request/10) (jamartis, jchaloup), opened 2026-10-30: needs a rebase (spec conflict)
- [httpd#55](https://src.fedoraproject.org/rpms/httpd/pull-request/55) (luhliarik, jorton), opened 2026-11-24: needs a rebase (only the Release line and changelog conflict)
- [gpgme#26](https://src.fedoraproject.org/rpms/gpgme/pull-request/26): mhlavink raised a concern about verifying GnuPG with Sequoia; under discussion; also conflicts with the 2.3.1 update

## 3. Not in ELN: fast-forward, no response (90)

| PR | Opened | Maintainers |
|---|---|---|
| [dd_rescue#2](https://src.fedoraproject.org/rpms/dd_rescue/pull-request/2) | 2026-10-29 | rebus, ndim, jussilehtola |
| [gsi-openssh#8](https://src.fedoraproject.org/rpms/gsi-openssh/pull-request/8) | 2026-10-29 | ellert |
| [openresolv#2](https://src.fedoraproject.org/rpms/openresolv/pull-request/2) | 2026-10-29 | pemensik |
| [NetworkManager-strongswan#4](https://src.fedoraproject.org/rpms/NetworkManager-strongswan/pull-request/4) | 2026-11-02 | pemensik |
| [ansible-collection-dellemc-openmanage#3](https://src.fedoraproject.org/rpms/ansible-collection-dellemc-openmanage/pull-request/3) | 2026-11-02 | thebeanogamer |
| [anymeal#2](https://src.fedoraproject.org/rpms/anymeal/pull-request/2) | 2026-11-02 | fed500 |
| [apachetop#1](https://src.fedoraproject.org/rpms/apachetop/pull-request/1) | 2026-11-02 | robert |
| [basez#1](https://src.fedoraproject.org/rpms/basez/pull-request/1) | 2026-11-02 | jonathanspw |
| [batctl#1](https://src.fedoraproject.org/rpms/batctl/pull-request/1) | 2026-11-02 | heffer, linville |
| [bcachefs-tools#17](https://src.fedoraproject.org/rpms/bcachefs-tools/pull-request/17) | 2026-11-02 | ngompa |
| [budgie-backgrounds#1](https://src.fedoraproject.org/rpms/budgie-backgrounds/pull-request/1) | 2026-11-02 | joshstrobl |
| [budgie-desktop-defaults#1](https://src.fedoraproject.org/rpms/budgie-desktop-defaults/pull-request/1) | 2026-11-02 | joshstrobl |
| [budgie-desktop#6](https://src.fedoraproject.org/rpms/budgie-desktop/pull-request/6) | 2026-11-02 | joshstrobl |
| [clang15#3](https://src.fedoraproject.org/rpms/clang15/pull-request/3) | 2026-11-02 | frantisekz, tuliom |
| [conflict#1](https://src.fedoraproject.org/rpms/conflict/pull-request/1) | 2026-11-02 | fed500 |
| [davfs2#3](https://src.fedoraproject.org/rpms/davfs2/pull-request/3) | 2026-11-02 | fschwarz, jonathanspw |
| [dbus-glib#7](https://src.fedoraproject.org/rpms/dbus-glib/pull-request/7) | 2026-11-02 | walters, rstrode, rhughes |
| [disorderfs#1](https://src.fedoraproject.org/rpms/disorderfs/pull-request/1) | 2026-11-02 | fepitre |
| [freetalk#2](https://src.fedoraproject.org/rpms/freetalk/pull-request/2) | 2026-11-02 | fed500 |
| [gencolormap#1](https://src.fedoraproject.org/rpms/gencolormap/pull-request/1) | 2026-11-02 | dcavalca |
| [haunt#1](https://src.fedoraproject.org/rpms/haunt/pull-request/1) | 2026-11-02 | fed500 |
| [hello#4](https://src.fedoraproject.org/rpms/hello/pull-request/4) | 2026-11-02 | petersen |
| [jigdo#1](https://src.fedoraproject.org/rpms/jigdo/pull-request/1) | 2026-11-03 | salimma |
| [kronometer#1](https://src.fedoraproject.org/rpms/kronometer/pull-request/1) | 2026-11-03 | andreamtp |
| [kvantum#5](https://src.fedoraproject.org/rpms/kvantum/pull-request/5) | 2026-11-03 | principis, eclipseo |
| [libeatmydata#2](https://src.fedoraproject.org/rpms/libeatmydata/pull-request/2) | 2026-11-03 | trawets |
| [libgnt#1](https://src.fedoraproject.org/rpms/libgnt/pull-request/1) | 2026-11-03 | jskarvad |
| [lld15#2](https://src.fedoraproject.org/rpms/lld15/pull-request/2) | 2026-11-03 | frantisekz, tuliom |
| [mooltipass-udev#1](https://src.fedoraproject.org/rpms/mooltipass-udev/pull-request/1) | 2026-11-03 | principis |
| [mucalc#1](https://src.fedoraproject.org/rpms/mucalc/pull-request/1) | 2026-11-03 | dcavalca |
| [nettle3.10#3](https://src.fedoraproject.org/rpms/nettle3.10/pull-request/3) | 2026-11-03 | ueno |
| [nilfs-utils#2](https://src.fedoraproject.org/rpms/nilfs-utils/pull-request/2) | 2026-11-03 | sandeen |
| [postfix-mta-sts-resolver#6](https://src.fedoraproject.org/rpms/postfix-mta-sts-resolver/pull-request/6) | 2026-11-03 | thebeanogamer |
| [python-authres#1](https://src.fedoraproject.org/rpms/python-authres/pull-request/1) | 2026-11-03 | sdgathman, salimma |
| [python-patatt#2](https://src.fedoraproject.org/rpms/python-patatt/pull-request/2) | 2026-11-03 | salimma |
| [python-zstarfile#1](https://src.fedoraproject.org/rpms/python-zstarfile/pull-request/1) | 2026-11-03 | gotmax23 |
| [reprotest#1](https://src.fedoraproject.org/rpms/reprotest/pull-request/1) | 2026-11-03 | fepitre |
| [rhythmbox-alternative-toolbar#3](https://src.fedoraproject.org/rpms/rhythmbox-alternative-toolbar/pull-request/3) | 2026-11-03 | mochaa |
| [rush#1](https://src.fedoraproject.org/rpms/rush/pull-request/1) | 2026-11-03 | sthiell |
| [sord#2](https://src.fedoraproject.org/rpms/sord/pull-request/2) | 2026-11-03 | tartina, nphilipp |
| [sratom#1](https://src.fedoraproject.org/rpms/sratom/pull-request/1) | 2026-11-03 | tartina, nphilipp |
| [swappy#3](https://src.fedoraproject.org/rpms/swappy/pull-request/3) | 2026-11-03 | ngompa, wef |
| [trader#2](https://src.fedoraproject.org/rpms/trader/pull-request/2) | 2026-11-03 | zaitseff |
| [trafficserver#7](https://src.fedoraproject.org/rpms/trafficserver/pull-request/7) | 2026-11-03 | jered |
| [trojan#2](https://src.fedoraproject.org/rpms/trojan/pull-request/2) | 2026-11-03 | yanqiyu |
| [vim-latex#1](https://src.fedoraproject.org/rpms/vim-latex/pull-request/1) | 2026-11-03 | principis |
| [wob#2](https://src.fedoraproject.org/rpms/wob/pull-request/2) | 2026-11-03 | ngompa, wef |
| [xalan-c#5](https://src.fedoraproject.org/rpms/xalan-c/pull-request/5) | 2026-11-03 | fed500 |
| [xload#5](https://src.fedoraproject.org/rpms/xload/pull-request/5) | 2026-11-03 | jdekloe, aekoroglu |
| [xmodmap#2](https://src.fedoraproject.org/rpms/xmodmap/pull-request/2) | 2026-11-03 | whot, ajax, ofourdan |
| [xstdcmap#2](https://src.fedoraproject.org/rpms/xstdcmap/pull-request/2) | 2026-11-03 | dcavalca |
| [xwininfo#2](https://src.fedoraproject.org/rpms/xwininfo/pull-request/2) | 2026-11-03 | ajax, humaton |
| [anet#1](https://src.fedoraproject.org/rpms/anet/pull-request/1) | 2026-11-04 | rombobeorn |
| [cproto#4](https://src.fedoraproject.org/rpms/cproto/pull-request/4) | 2026-11-04 | jnovy |
| [gpgmepp#1](https://src.fedoraproject.org/rpms/gpgmepp/pull-request/1) | 2026-11-04 | mhlavink |
| [libstrophe#1](https://src.fedoraproject.org/rpms/libstrophe/pull-request/1) | 2026-11-04 | fed500 |
| [llvm15#5](https://src.fedoraproject.org/rpms/llvm15/pull-request/5) | 2026-11-04 | frantisekz, tuliom |
| [llvm19#10](https://src.fedoraproject.org/rpms/llvm19/pull-request/10) | 2026-11-04 | carlwgeorge, nikic, rcallicotte |
| [python-b4#12](https://src.fedoraproject.org/rpms/python-b4/pull-request/12) | 2026-11-04 | salimma, mripard |
| [python-oslo-metrics#4](https://src.fedoraproject.org/rpms/python-oslo-metrics/pull-request/4) | 2026-11-04 | hiwkby |
| [python-pskc#2](https://src.fedoraproject.org/rpms/python-pskc/pull-request/2) | 2026-11-04 | gbcox, orion |
| [qgpgme#1](https://src.fedoraproject.org/rpms/qgpgme/pull-request/1) | 2026-11-04 | mhlavink |
| [setxkbmap#2](https://src.fedoraproject.org/rpms/setxkbmap/pull-request/2) | 2026-11-04 | whot |
| [slurp#1](https://src.fedoraproject.org/rpms/slurp/pull-request/1) | 2026-11-04 | ngompa |
| [ssh-audit#5](https://src.fedoraproject.org/rpms/ssh-audit/pull-request/5) | 2026-11-04 | neil |
| [xev#2](https://src.fedoraproject.org/rpms/xev/pull-request/2) | 2026-11-04 | ajax |
| [xlsclients#2](https://src.fedoraproject.org/rpms/xlsclients/pull-request/2) | 2026-11-04 | ajax |
| [xvinfo#2](https://src.fedoraproject.org/rpms/xvinfo/pull-request/2) | 2026-11-04 | ajax |
| [xwud#2](https://src.fedoraproject.org/rpms/xwud/pull-request/2) | 2026-11-04 | aekoroglu, ajax, ofourdan |
| [borgbackup#6](https://src.fedoraproject.org/rpms/borgbackup/pull-request/6) | 2026-11-05 | fschwarz |
| [clang18#9](https://src.fedoraproject.org/rpms/clang18/pull-request/9) | 2026-11-05 | petersen |
| [i3#5](https://src.fedoraproject.org/rpms/i3/pull-request/5) | 2026-11-05 | defolos, cicku, fale |
| [i3lock#4](https://src.fedoraproject.org/rpms/i3lock/pull-request/4) | 2026-11-05 | defolos, cicku, fale |
| [lld18#5](https://src.fedoraproject.org/rpms/lld18/pull-request/5) | 2026-11-05 | petersen |
| [llvm18#4](https://src.fedoraproject.org/rpms/llvm18/pull-request/4) | 2026-11-05 | petersen |
| [skribilo#1](https://src.fedoraproject.org/rpms/skribilo/pull-request/1) | 2026-11-05 | fed500 |
| [cscppc#1](https://src.fedoraproject.org/rpms/cscppc/pull-request/1) | 2026-11-06 | kdudka, lzaoral, svashisht |
| [csdiff#3](https://src.fedoraproject.org/rpms/csdiff/pull-request/3) | 2026-11-06 | kdudka, lzaoral, svashisht |
| [cswrap#2](https://src.fedoraproject.org/rpms/cswrap/pull-request/2) | 2026-11-06 | kdudka, lzaoral, svashisht |
| [llvm14#2](https://src.fedoraproject.org/rpms/llvm14/pull-request/2) | 2026-11-06 | nikic, tstellar, kalev |
| [llvm20#7](https://src.fedoraproject.org/rpms/llvm20/pull-request/7) | 2026-11-06 | tstellar |
| [mingw-pcre#3](https://src.fedoraproject.org/rpms/mingw-pcre/pull-request/3) | 2026-11-06 | sailer |
| [pass-audit#1](https://src.fedoraproject.org/rpms/pass-audit/pull-request/1) | 2026-11-06 | xdbob |
| [python-gnupg#4](https://src.fedoraproject.org/rpms/python-gnupg/pull-request/4) | 2026-11-06 | pwouters, rominf, rommell |
| [znc#12](https://src.fedoraproject.org/rpms/znc/pull-request/12) | 2026-11-06 | neil, dcavalca, turboben |
| [guile-gnutls#1](https://src.fedoraproject.org/rpms/guile-gnutls/pull-request/1) | 2026-11-16 | zfridric |
| [libredwg#1](https://src.fedoraproject.org/rpms/libredwg/pull-request/1) | 2026-11-16 | fed500 |
| [ant-antunit#2](https://src.fedoraproject.org/rpms/ant-antunit/pull-request/2) | 2026-11-24 | didiksupriadi41, mizdebsk, orion |
| [apache-commons-text#1](https://src.fedoraproject.org/rpms/apache-commons-text/pull-request/1) | 2026-11-24 | didiksupriadi41 |
| [fedrq#4](https://src.fedoraproject.org/rpms/fedrq/pull-request/4) | 2026-11-24 | gotmax23 |

## 4. Not in ELN: rawhide moved since

- [compat-gpgme124#2](https://src.fedoraproject.org/rpms/compat-gpgme124/pull-request/2) (mhlavink), opened 2026-11-06: needs a rebase (spec conflict)
- [csmock#2](https://src.fedoraproject.org/rpms/csmock/pull-request/2) (kdudka, lzaoral, svashisht), opened 2026-11-02: needs a rebase (spec conflict)
- [forgejo#2](https://src.fedoraproject.org/rpms/forgejo/pull-request/2) (nphilipp-rh, nphilipp), opened 2026-11-04: merges cleanly
- [jalv#2](https://src.fedoraproject.org/rpms/jalv/pull-request/2) (tartina), opened 2026-11-02: needs a rebase (spec conflict)
- [knot-resolver#8](https://src.fedoraproject.org/rpms/knot-resolver/pull-request/8) (jruzicka), opened 2026-11-04: needs a rebase (spec conflict)
- [mat2#4](https://src.fedoraproject.org/rpms/mat2/pull-request/4) (infraw), opened 2026-11-05: needs a rebase (spec conflict)
- [rabbitmq-server#18](https://src.fedoraproject.org/rpms/rabbitmq-server/pull-request/18) (peter, jeckersb, rjones), opened 2026-11-03: merges cleanly
- [wget2#24](https://src.fedoraproject.org/rpms/wget2/pull-request/24) (ngompa, jonathanspw, mruprich), opened 2026-11-06: needs a rebase (spec conflict)

## Not for a proven packager

- [SDL3_net#1](https://src.fedoraproject.org/rpms/SDL3_net/pull-request/1): suve (2026-11-04): looks okay; will merge with the next upstream release
- [kuserfeedback#1](https://src.fedoraproject.org/rpms/kuserfeedback/pull-request/1): yselkowitz (2026-11-17): unused KF5 package, suggested for retirement
