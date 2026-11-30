# Stale openpgpverify PRs in ELN packages, for a proven packager (2026-11-30)

These are our openpgpverify PRs that are still open in packages that are
part of ELN ([eln#610](https://github.com/fedora-eln/eln/issues/610)), with
no maintainer response for 2.5+ weeks. A change merged in rawhide reaches
ELN only with a new rawhide build, so each needs a merge **and** a build.

Data from the Pagure API (comments, CI flags) and a fetch of each PR against
the current rawhide branch. "Fast-forward" means rawhide has not changed
since the PR was made, so what CI built is exactly what gets merged. In all
of them the Packit scratch builds for rawhide and ELN pass; rpmlint and
rpminspect failures are the usual ones these packages have without the
change.

## Ready: fast-forward, no response (16)

| PR | Opened | Maintainers |
|---|---|---|
| [autoconf-archive#8](https://src.fedoraproject.org/rpms/autoconf-archive/pull-request/8) | 2026-10-23 | amigadave, cicku |
| [ldns#10](https://src.fedoraproject.org/rpms/ldns/pull-request/10) | 2026-10-23 | pwouters, pemensik |
| [libmnl#4](https://src.fedoraproject.org/rpms/libmnl/pull-request/4) | 2026-10-23 | hushan |
| [libnetfilter_conntrack#4](https://src.fedoraproject.org/rpms/libnetfilter_conntrack/pull-request/4) | 2026-10-23 | stingray |
| [lttng-ust#3](https://src.fedoraproject.org/rpms/lttng-ust/pull-request/3) | 2026-10-23 | mjeanson, kstewart |
| [expat#8](https://src.fedoraproject.org/rpms/expat/pull-request/8) | 2026-10-27 | jorton, tkorbar |
| [xterm#5](https://src.fedoraproject.org/rpms/xterm/pull-request/5) | 2026-10-27 | tkorbar |
| [nmstate#153](https://src.fedoraproject.org/rpms/nmstate/pull-request/153) | 2026-10-29 | cathay4t, ffmancera |
| [wayland#10](https://src.fedoraproject.org/rpms/wayland/pull-request/10) | 2026-11-04 | ajax, jexposit, ofourdan |
| [libtasn1#8](https://src.fedoraproject.org/rpms/libtasn1/pull-request/8) | 2026-11-05 | simo, zfridric |
| [pdfio#5](https://src.fedoraproject.org/rpms/pdfio/pull-request/5) | 2026-11-05 | zdohnal |
| [dhcpcd#29](https://src.fedoraproject.org/rpms/dhcpcd/pull-request/29) | 2026-11-06 | pemensik, mosvald |
| [pyparted#5](https://src.fedoraproject.org/rpms/pyparted/pull-request/5) | 2026-11-06 | dcantrell, bcl |
| [time#7](https://src.fedoraproject.org/rpms/time/pull-request/7) | 2026-11-06 | opohorel, ppisar |
| [usbredir#3](https://src.fedoraproject.org/rpms/usbredir/pull-request/3) | 2026-11-06 | jwrdegoede |
| [nettle#17](https://src.fedoraproject.org/rpms/nettle/pull-request/17) | 2026-11-09 | dwmw2, ueno |

nettle#17 also refreshes the expired nettle release key.

## Reviewed, fix pushed, no reply since (1)

- [aide#16](https://src.fedoraproject.org/rpms/aide/pull-request/16)
  (alakatos, zfridric): on 2026-11-12 alakatos said the change looks good and
  works, but the ELN build failed on the expired key of the bundled nettle.
  The PR was updated the same day with a refreshed nettle keyring; the ELN
  scratch build passes. Fast-forward.

## Merge cleanly, but rawhide moved since (2)

Not a fast-forward; a rebase before merging keeps the history linear.

- [poppler#7](https://src.fedoraproject.org/rpms/poppler/pull-request/7)
  (mkasik), opened 2026-10-29: 1 commit in rawhide since (CVE patches,
  2026-11-10). The ELN scratch build is stuck "pending".
- [samba#46](https://src.fedoraproject.org/rpms/samba/pull-request/46)
  (asn, gd), opened 2026-11-05: 2 commits in rawhide since. The installability
  check fails for both rawhide and ELN.

## Need a rebase first (2)

Rawhide changed the spec since and the PR no longer merges.

- [bzip2#10](https://src.fedoraproject.org/rpms/bzip2/pull-request/10)
  (jamartis), opened 2026-10-30: conflicts with the CVE-2026-42250 fix
  (2026-11-12).
- [libguestfs#12](https://src.fedoraproject.org/rpms/libguestfs/pull-request/12)
  (rjones), opened 2026-11-04: conflicts with 1.61.6 (2026-11-07).

## Not stale, not for a proven packager

- [gpgme#26](https://src.fedoraproject.org/rpms/gpgme/pull-request/26):
  mhlavink raised a concern about GnuPG's sources being verified with
  Sequoia; under discussion. It also conflicts with the 2.3.1 update.
- [apache-commons-net#7](https://src.fedoraproject.org/rpms/apache-commons-net/pull-request/7),
  [e2fsprogs#12](https://src.fedoraproject.org/rpms/e2fsprogs/pull-request/12),
  [httpd#55](https://src.fedoraproject.org/rpms/httpd/pull-request/55):
  opened 2026-11-24.
- [nginx#26](https://src.fedoraproject.org/rpms/nginx/pull-request/26)
  (enables openpgpverify for ELN in an already converted spec): opened
  2026-11-20.
