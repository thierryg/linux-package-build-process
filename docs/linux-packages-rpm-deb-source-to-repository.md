---
title: "Building Linux Packages"
subtitle: "RPM, DEB, and Others, from Source Code to Repository"
date: 2026-12-03
lang: en-US
---

# 1. Overview

A **package** is an archive that contains ready-to-install files plus **metadata**:

- name, version, architecture;
- dependencies and conflicts;
- scripts to run at installation and removal;
- file digests and signature.

The package manager (rpm/dnf, dpkg/apt, pacman, apk) uses it to install, upgrade, verify, and remove software cleanly, while keeping a database of what is installed.

Producing a professional package takes more than "compile and archive." It is a ten-step pipeline, and distributions and companies automate most of it:

1. **Upstream source** (*upstream*): a published `tar.gz` archive or a Git tag, verified (signature, checksum).
2. **Packaging recipe**: `.spec` (RPM), `debian/` directory (DEB), `PKGBUILD` (Arch), `APKBUILD` (Alpine), BitBake recipe (Yocto). It describes how to configure, compile, install, and split the result.
3. **Source package**: SRPM (`.src.rpm`), or the `.dsc` + `.orig.tar.*` + `.debian.tar.*` trio. This is the unit you submit to a build system.
4. **Clean build**: in an isolated, minimal environment (chroot, container, VM) that contains only the declared build dependencies. Tools: mock, sbuild, pbuilder, OBS, Koji, Launchpad, `extra-x86_64-build`.
5. **Binary packages**: `.rpm`, `.deb`, `.pkg.tar.zst`, `.apk`, one per architecture, plus the debug symbol packages.
6. **Quality control**: rpmlint, lintian, namcap, recipe tests (`%check`, `dh_auto_test`), installation tests (autopkgtest, piuparts, tmt).
7. **Signing**: GPG (OpenPGP) on the package (RPM) or on the repository metadata (APT), often by a dedicated service with an HSM.
8. **Publication to a repository**: generation of the indexes (`repodata/`, `Release`/`Packages`), then mirrors.
9. **Promotion**: moving from test repositories to stable (Bodhi, britney, `-proposed` repositories, internal `dev` → `staging` → `prod` channels).
10. **Installation on the user's system**: the client downloads the indexes, verifies the signatures, resolves the dependencies (libsolv, apt), and applies the transaction.

![Figure 1.1: The packaging pipeline, from upstream source to the user's client.](diagrams/fig-1-1-packaging-pipeline.svg)

## 1.1 Format and Distribution Families

| Family | Binary format | Source package | Low-level tool | High-level tool | Distributions | Official build system |
|---|---|---|---|---|---|---|
| RPM (Red Hat) | `.rpm` | `.src.rpm` (spec + sources) | `rpm`, `rpmbuild` | `dnf` (`yum`) | Fedora, RHEL, CentOS Stream, Rocky, AlmaLinux, Oracle Linux, Amazon Linux | Koji (+ mock), Copr |
| RPM (SUSE) | `.rpm` | `.src.rpm` | `rpm` | `zypper` | openSUSE Tumbleweed and Leap, SLES, SLE Micro | Open Build Service |
| RPM (others) | `.rpm` | `.src.rpm` | `rpm` | `urpmi`, `dnf`, `tdnf` | Mageia, OpenMandriva, Photon OS, Azure Linux, ALT Linux (`apt-rpm`) | specific to each |
| DEB | `.deb` (`.udeb` for the installer) | `.dsc` + tarballs | `dpkg`, `dpkg-deb` | `apt` | Debian, Ubuntu, Linux Mint, Raspberry Pi OS, Kali, Pop!_OS, Devuan | buildd + wanna-build (Debian), Launchpad (Ubuntu) |
| pacman | `.pkg.tar.zst` | `PKGBUILD` | `pacman -U`, `makepkg` | `pacman` | Arch, Manjaro, EndeavourOS | devtools (chroots), official repositories and AUR |
| apk | `.apk` | `APKBUILD` | `apk`, `abuild` | `apk` | Alpine, postmarketOS, Chimera | Alpine builders |
| Source | optional binaries | `ebuild` | `emerge` (Portage) | `emerge` | Gentoo, ChromeOS (internally) | local compilation |
| Functional | NAR in `/nix/store` | Nix expression, Guix Scheme | `nix`, `guix` | `nix`, `nixos-rebuild` | NixOS, Guix System | Hydra, Cuirass |
| Embedded | `.ipk`, `.rpm`, `.deb`, or image | BitBake recipes, Buildroot | `opkg` | `opkg`, frozen image | Yocto, OpenWrt, Buildroot | BitBake, OpenWrt SDK |
| Universal | Flatpak, Snap, AppImage, OCI image | manifest, `snapcraft.yaml` | `flatpak`, `snap` | same | all | Flathub, Snap Store, OCI registries |

## 1.2 Roles in an Organization

| Role | Responsibility | Typical tools |
|---|---|---|
| Upstream developer | publish tagged releases, a standard build (`make install DESTDIR=`), a clear license | Git, CMake, Meson |
| Package maintainer (*packager*) | recipe, patches, tracking upstream releases, security | rpmdevtools, gbp, osc, fedpkg |
| Release / build engineer | build systems, chroots, signing, repositories, promotion | Koji, OBS, Jenkins, GitLab CI, Pulp, aptly |
| Security team | keys, HSM, CVEs, SBOM, security advisories | sigul, HSM PKCS#11, Trivy, Syft |
| Operations | repository consumption, mirrors, version pinning | Satellite/Foreman, Uyuni, Landscape, aptly snapshots |

The golden rule of all these workflows: **a binary package must be reproducible bit for bit from the source package and a declared environment**. Everything that follows (clean chroots, declared build dependencies, reproducible builds, signatures, provenance) derives from it.

# 2. Package Anatomy

## 2.1 RPM Format

An `.rpm` file (format v4, used by all current distributions) consists of four consecutive parts:

```text
name-version-release.arch.rpm
├── Lead          96 bytes, magic ED AB EE DB: legacy, ignored by modern rpm (except for identification)
├── Signature     "header"-format header (magic 8E AD E8 01), 8-byte aligned
│   ├── RSAHEADER / OPENPGP   OpenPGP signature of the main header
│   ├── SHA256HEADER          digest of the main header
│   └── PAYLOADSIZE, (legacy MD5, SHA1)
├── Header        main header: index of "tags" + data area
│   ├── NAME, EPOCH, VERSION, RELEASE, ARCH, LICENSE, URL, SUMMARY, DESCRIPTION
│   ├── REQUIRENAME/FLAGS/VERSION, PROVIDE*, CONFLICT*, OBSOLETE*, RECOMMEND*...
│   ├── BASENAMES, DIRNAMES, FILEMODES, FILEDIGESTS (SHA-256), FILEFLAGS (%config, %doc)
│   ├── PREIN, POSTIN, PREUN, POSTUN, TRIGGER*, FILETRIGGER* (scriptlets)
│   ├── PAYLOADDIGEST, PAYLOADCOMPRESSOR (zstd, xz, gzip)
│   └── SOURCERPM, BUILDHOST, BUILDTIME, CHANGELOG*
└── Payload       compressed cpio (newc) archive of the files, paths relative to /
```

- **Signature**: the OpenPGP signature covers the header. The header contains the digest of the payload (`PAYLOADDIGEST`) and of each file. A single signature therefore protects the whole package.
- **Installed database**: rpm copies the header of each installed package into its database (`/var/lib/rpm/rpmdb.sqlite` since RPM 4.16). This is what makes `rpm -V` (file verification) and `rpm -qf` (which package owns a file) possible.
- **RPM 6**: RPM 6.0 (2025) introduces a v6 package format (modernized digests and signatures, support for multiple signatures) and key management by full fingerprint. It still reads and produces v4. Distributions are adopting it gradually: check your distribution's default format.

```sh
rpm -qip package.rpm                  # metadata
rpm -qlvp package.rpm                 # files
rpm -qp --requires --provides package.rpm
rpm -qp --scripts package.rpm         # scriptlets
rpm -Kv package.rpm                   # digests and signature
rpm2cpio package.rpm | cpio -idmv     # extract without installing (or rpm2archive)
rpm -qp --qf '%{NAME} %{EPOCH}:%{VERSION}-%{RELEASE} %{PAYLOADCOMPRESSOR}\n' package.rpm
```

## 2.2 DEB Format

A `.deb` is an **ar** archive that contains three members, in this mandatory order:

```text
name_version-revision_arch.deb   (ar archive, magic "!<arch>")
├── debian-binary         "2.0\n": format version
├── control.tar.xz        metadata (or .gz, .zst)
│   ├── control           fields: Package, Version, Architecture, Depends, Description...
│   ├── md5sums           MD5 digest of each file (verification, not security)
│   ├── conffiles         configuration files to preserve
│   ├── preinst, postinst, prerm, postrm   (maintainer scripts)
│   ├── triggers          dpkg triggers (interest, activate)
│   └── shlibs, symbols   provided libraries (library packages)
└── data.tar.xz           installed files, paths ./usr/..., ./etc/... (or .zst, .gz)
```

- **No signature in the package** (in practice): APT security comes from the chain signed `InRelease` → `Packages` digests → SHA-256 digest of each `.deb` (section 12). `debsigs` and `dpkg-sig` exist but are rarely used.
- **Installed database**: `/var/lib/dpkg/status` (text file, one paragraph per package) and `/var/lib/dpkg/info/<package>.{list,md5sums,postinst,...}`.
- **Compression**: xz by default in Debian. Ubuntu has used zstd since 21.10. dpkg has accepted zstd since 1.21.18.

```sh
dpkg-deb -I package.deb               # control and size
dpkg-deb -c package.deb               # contents
dpkg-deb -x package.deb dir/; dpkg-deb -e package.deb dir/DEBIAN
ar t package.deb                      # debian-binary, control.tar.xz, data.tar.xz
dpkg -s name; dpkg -L name; dpkg -S /usr/bin/x
debsums -c name                       # verify the installed files
```

## 2.3 pacman and apk Formats

```text
name-version-pkgrel-arch.pkg.tar.zst   (Arch: zstd-compressed tar)
├── .PKGINFO      pkgname, pkgver, depend, provides, conflict, size...
├── .BUILDINFO    build environment (installed packages, options), for reproducibility
├── .MTREE        file list with modes and digests (gzip)
├── .INSTALL      pre_install, post_install, pre_upgrade... functions (optional)
└── usr/ etc/ ... files; detached signature in a .sig file alongside

name-version-rN.apk                    (Alpine, apk v2: three concatenated gzip streams)
├── stream 1: .SIGN.RSA.<key>.rsa.pub   signature of the control stream
├── stream 2: .PKGINFO (+ .pre-install, .post-install...), contains datahash = SHA-256 of stream 3
└── stream 3: files (tar)
```

Alpine is preparing **apk v3** (ADB binary format, apk-tools 3), already used by OpenWrt. The chaining principle (signature → control → data digest) is preserved.

## 2.4 Dependency Metadata

| Relation | RPM | DEB | Meaning |
|---|---|---|---|
| Hard dependency | `Requires:` | `Depends:` | must be installed (and configured first, for DEB) |
| Before unpacking | `Requires(pre):` | `Pre-Depends:` | must be operational even before unpacking |
| Weak | `Recommends:`, `Suggests:`, `Supplements:`, `Enhances:` | `Recommends:`, `Suggests:`, `Enhances:` | installed by default (Recommends) or suggested |
| Conflict | `Conflicts:` | `Conflicts:`, `Breaks:` | cannot coexist; `Breaks` allows unpacking but not configuration |
| Replacement | `Obsoletes:` | `Replaces:` + `Breaks:` (+ transitional package) | renaming, merging packages |
| Provision | `Provides:` (versionable) | `Provides:` (versionable since dpkg 1.17) | virtual packages (`mail-transport-agent`, `webserver`) |
| Build | `BuildRequires:` | `Build-Depends`, `-Arch`, `-Indep`, `Build-Conflicts` | installed in the build chroot |
| Boolean | *rich deps*: `(a or b)`, `(a if b)`, `(a with b)` | alternatives `a` \| `b`, qualifiers `[amd64]`, `<!nocheck>`, `:any`, `:native` | |
| Automatic | ELF sonames (`libssl.so.3()(64bit)`), interpreters (`/usr/bin/python3`), `pkgconfig(...)`, `python3dist(...)`, `perl(...)` | `${shlibs:Depends}`, `${misc:Depends}`, `${python3:Depends}`, `${perl:Depends}` | computed at build time |

Version operators: RPM `<` `<=` `=` `>=` `>`, DEB `<<` `<=` `=` `>=` `>>`. Automatic dependency generation is the most important mechanism in both formats: the packager almost never declares libraries by hand.

## 2.5 Versions and Comparison Algorithms

**Form**: RPM `[epoch:]version-release` (NEVRA: `name-epoch:version-release.arch`); DEB `[epoch:]upstream_version[-debian_revision]`.

- **epoch**: integer, 0 by default, takes precedence over everything else. You increment it when the upstream version scheme goes backward (`2024.1` after `5.0`). It is never decremented.
- **release / debian_revision**: packaging version (`1.fc41`, `3.el9_4`, `1ubuntu2`, `2+deb12u1`). The *dist tag* (`%{?dist}`) differentiates distributions.
- **Pre-releases**: `~` sorts **before** everything, even before the end of the string (`1.0~rc1 < 1.0`). RPM 4.15+ adds `^` for post-release snapshots (`1.0 < 1.0^20250101git1a2b < 1.0.1`).

The `rpmvercmp(a, b)` algorithm, applied to the epoch, then the version, then the release:

![Figure 2.1: The rpmvercmp(a, b) algorithm.](diagrams/fig-2-1-rpmvercmp.svg)

The `dpkg --compare-versions` algorithm (the `verrevcmp` function) alternates a **non-numeric** part, then a **numeric** part.

1. Non-numeric part: character-by-character comparison, with the order `~` < end of string < letters < other symbols (`+`, `.`, `-`).
2. Numeric part: integer comparison (leading zeros ignored, empty = 0).
3. Repeat until a difference or the end. The Debian revision is compared the same way, after the upstream version.

| Comparison | RPM | dpkg | Remark |
|---|---|---|---|
| `1.0~rc1` vs `1.0` | older | older | common convention |
| `1.0a` vs `1.0` | newer | newer | |
| `1.0.a` vs `1.0.1` | **older** (numeric segment wins) | **newer** (letter > start of number) | the two algorithms diverge: avoid these versions |
| `1.0+git` vs `1.0` | newer (RPM ignores `+`, `git` remains) | newer | |
| `1.01` vs `1.1` | equal | equal | zeros ignored |
| `2:1.0` vs `3.0` | newer | newer | the epoch wins |

```sh
rpmdev-vercmp 1.0~rc1 1.0          # rpmdevtools
rpm --eval '%{lua: print(rpm.vercmp("1.0^1", "1.0.1"))}'
dpkg --compare-versions 1.0~rc1 lt 1.0 && echo older
```

# 3. From Source Code to Binary

Every packaging recipe, whatever the format, calls the **upstream build system** in three stages (configure, compile, install into a temporary root), then splits and describes the result. A project that is easy to package follows four conventions:

- `make install` (or equivalent) accepts **DESTDIR**;
- paths are configurable (`--prefix`, `--libdir`, `--sysconfdir`);
- the build downloads nothing;
- the tests can run without network access.

## 3.1 Generic Packaging Algorithm

![Figure 3.1: Generic packaging algorithm.](diagrams/fig-3-1-generic-packaging-algorithm.svg)

## 3.2 Build Systems and How Packaging Invokes Them

| System | Configure | Compile | Install | Test | Packaging support |
|---|---|---|---|---|---|
| make alone | (variables) | `make` | `make install DESTDIR=$DESTDIR PREFIX=/usr` | `make check` | `%make_build`, `%make_install`; `dh_auto_*` |
| Autotools | `./configure --prefix=/usr ...` (after `autoreconf -fi` if needed) | `make -jN` | `make install DESTDIR=` | `make check` | `%configure`; dh (automatic `autoreconf`, compat ≥ 10) |
| CMake | `cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=RelWithDebInfo` | `cmake --build build` | `DESTDIR=... cmake --install build` | `ctest` | `%cmake`, `%cmake_build`, `%cmake_install`; `--buildsystem=cmake` |
| Meson | `meson setup build --prefix=/usr --buildtype=plain` | `meson compile -C build` | `meson install -C build --destdir` | `meson test` | `%meson*`; dh detects `meson.build` |
| Cargo (Rust) | (vendored dependencies or `rust-*` packages) | `cargo build --release --offline` | copy of `target/release/x` | `cargo test` | `rust2rpm`, `%cargo_*`; `dh-cargo`, `debcargo` |
| Go | `GOFLAGS=-mod=vendor` | `go build -trimpath -buildmode=pie` | copy | `go test` | `go2rpm`, `%gobuild`; `dh-golang` |
| Python | (PEP 517) | `python -m build --wheel --no-isolation` | `python -m installer --destdir=` | `pytest` | `%pyproject_wheel`, `%pyproject_install`; pybuild (`dh --with python3`) |
| Node.js | `npm ci --offline` | `npm run build` | copy of `dist/`, vendored `node_modules` | `npm test` | `nodejs-packaging`; `pkg-js-tools` |
| Java | Maven, Gradle | `mvn -o package` | copy of the JARs | `mvn test` | `%mvn_build`, `%mvn_install` (javapackages); `maven-debian-helper` |
| Perl, Ruby | `perl Makefile.PL`, `gem build` | `make` | `make install` | `make test` | `%perl_*`, `gem2rpm`; `dh-perl`, `gem2deb` |

## 3.3 Rules Enforced by Distributions

- **FHS and paths**:
  - binaries in `/usr/bin`, libraries in `/usr/lib64` (RPM) or `/usr/lib/x86_64-linux-gnu` (Debian multiarch);
  - configuration in `/etc`, variable data in `/var`;
  - systemd units in `/usr/lib/systemd/system`;
  - never any file under `/usr/local` or in `/home`.
- **`/usr` merge** (*usrmerge*): `/bin`, `/sbin`, and `/lib` are links to `/usr`. Fedora and Debian 12+ are merged. Packages install under `/usr` only.
- **Compiler flags and hardening**: the distribution injects its flags through `%{optflags}`/`%{build_cflags}` (RPM, defined by `redhat-rpm-config`) or `dpkg-buildflags` (Debian):
  - `-O2 -g`;
  - `-D_FORTIFY_SOURCE=3`, `-fstack-protector-strong`, `-fstack-clash-protection`;
  - `-fcf-protection` (x86), `-fPIE -pie`;
  - `-Wl,-z,relro -Wl,-z,now`;
  - `-mbranch-protection=standard` (arm64).

  A Makefile that overwrites `CFLAGS` loses them: this is the most common packaging bug. `hardening-check` (Debian) and `annocheck` (Fedora) detect it.
- **Debug symbols**: the binary is compiled with `-g`, then `find-debuginfo` (RPM) or `dh_strip` (DEB) extracts the symbols into a separate file, stored by **build-id**. The result is a `-debuginfo`/`-debugsource` package (RPM) or a `-dbgsym` package (`.ddeb` on Ubuntu). debuginfod then serves them on demand.
- **No network during the build**: mock, sbuild, OBS, and Koji cut off network access. Everything must come from the declared sources or the build dependencies (*vendoring* for Go, Rust, and Node, or library packages).
- **Shared libraries**:
  - the soname (`libfoo.so.1`) goes in the library package;
  - the `libfoo.so` development link and the headers go in `-devel` (RPM) or `-dev` (DEB);
  - no unnecessary RPATH;
  - no static library unless explicitly requested;
  - embedded (*bundled*) copies of libraries are forbidden or must be declared (`Provides: bundled(x)`).

## 3.4 Reproducible Builds

A build is **reproducible** if two independent builds of the same source, in the same declared environment, produce bit-for-bit identical files. A third party can then verify that the distributed binary really matches the source. Sources of non-reproducibility and remedies:

| Cause | Remedy |
|---|---|
| timestamps (build date, mtime in archives) | `SOURCE_DATE_EPOCH` (date of the last changelog entry), `%clamp_mtime_to_source_date_epoch`, `tar --mtime --sort=name` |
| build paths in binaries | `-ffile-prefix-map=$PWD=.`, `-fdebug-prefix-map` |
| file order (readdir) | explicit sorting, disorderfs for testing |
| locale, time zone, user, hostname | environment fixed by the build tool |
| parallelism, randomness, hash order | deterministic compiler and generator options |

**Record the environment**: Debian publishes a `.buildinfo` file per build (exact packages in the chroot). Arch puts `.BUILDINFO` in the package. RPM records the build list in the Koji metadata.

**Verify**: reprotest and diffoscope compare two builds. The reproducible-builds.org site tracks the status per distribution, and rebuilderd rebuilds continuously.

```sh
dpkg-buildflags --get CFLAGS; dpkg-buildflags --status
rpm --eval '%{build_cflags}'; rpm --eval '%{build_ldflags}'
hardening-check /usr/bin/x          # Debian (devscripts)
annocheck /usr/bin/x                # Fedora (annobin)
readelf -n /usr/bin/x | grep 'Build ID'; readelf -d /usr/bin/x | grep -E 'RPATH|RUNPATH|SONAME'
reprotest 'dpkg-buildpackage -us -uc -b' '../*.deb'
diffoscope a.deb b.deb
```

# 4. RPM in Detail

## 4.1 Working Directory Tree

```text
~/rpmbuild/               (rpmdev-setuptree; %_topdir)
├── SPECS/       myproject.spec
├── SOURCES/     myproject-1.4.2.tar.gz, .patch files, additional files
├── BUILD/       extracted and compiled sources (%_builddir)
├── BUILDROOT/   temporary installation root (%buildroot = DESTDIR)
├── RPMS/        x86_64/*.rpm, noarch/*.rpm
└── SRPMS/       myproject-1.4.2-1.fc41.src.rpm
```

In a *dist-git* repository (Fedora, CentOS Stream), the `.spec`, the patches, and a `sources` file (digests of the tarballs stored in the *lookaside cache*) sit at the root of the Git repository, without this directory tree.

## 4.2 A Complete .spec File

```text
# Caution: in a spec, a comment must occupy the whole line,
# and a macro name that appears in it may be expanded (rpmbuild warning).
# Build option: rpmbuild --without tests to disable the tests.
%bcond_without tests

Name:           myproject
Version:        1.4.2
# Fedora (rpmautospec); elsewhere: 1%%{?dist}
Release:        %autorelease
Summary:        Packaging demonstration tool
# SPDX expression, mandatory in Fedora
License:        MIT AND Apache-2.0
URL:            https://example.org/myproject
Source0:        %{url}/releases/%{name}-%{version}.tar.gz
Source1:        %{url}/releases/%{name}-%{version}.tar.gz.asc
Source2:        gpgkey-upstream.asc
Source3:        myproject.service
Patch0:         0001-fix-config-path.patch

BuildRequires:  gcc, cmake >= 3.20, pkgconfig(openssl), systemd-rpm-macros, gnupg2
Requires:       %{name}-libs%{?_isa} = %{version}-%{release}
%{?systemd_requires}

%description
Demonstration tool, packaged according to the Fedora guidelines.

%package        libs
Summary:        Shared library for myproject
%description    libs
The libmyproject.so.1 library.

%package        devel
Summary:        Development files for myproject
Requires:       %{name}-libs%{?_isa} = %{version}-%{release}
%description    devel
Headers, libmyproject.so link, and pkg-config file.

%prep
%{gpgverify} --keyring='%{SOURCE2}' --signature='%{SOURCE1}' --data='%{SOURCE0}'
# Extract Source0 and apply all the patches
%autosetup -p1

# Configuration section (RPM 4.18 and later; before that: in the build section)
%conf
%cmake -DBUILD_TESTING=%{?with_tests:ON}%{!?with_tests:OFF}
%build
%cmake_build

%install
%cmake_install
install -Dpm 0644 %{SOURCE3} %{buildroot}%{_unitdir}/myproject.service

%check
%if %{with tests}
%ctest
%endif

%post
%systemd_post myproject.service
%preun
%systemd_preun myproject.service
%postun
%systemd_postun_with_restart myproject.service

%files
%license LICENSE
%doc README.md
%{_bindir}/myproject
%{_unitdir}/myproject.service
%config(noreplace) %{_sysconfdir}/myproject.conf
%{_mandir}/man1/myproject.1*

%files libs
%{_libdir}/libmyproject.so.1{,.*}

%files devel
%{_includedir}/myproject/
%{_libdir}/libmyproject.so
%{_libdir}/pkgconfig/myproject.pc

%changelog
%autochangelog
```

**RPM 4.20 and later: declarative build.** A `BuildSystem: cmake` line (with `BuildOption(conf): ...`) replaces the standard `%conf`, `%build`, `%install`, and `%check` sections, which are then supplied by the build system's macros. You keep only what differs.

## 4.3 Macros

- Macros are defined in `/usr/lib/rpm/macros`, `/usr/lib/rpm/macros.d/`, `/usr/lib/rpm/redhat/macros` (provided by `redhat-rpm-config` or, in SUSE, `rpm-config-SUSE`), and `~/.rpmmacros`.
- `%{name}` is mandatory. `%{?name}` expands to nothing if the macro is undefined. `%{!?name:x}` expands to `x` if it is undefined. `%{expr:...}` and `%{lua:...}` allow computation.
- **Paths**: `%{_prefix}` (/usr), `%{_bindir}`, `%{_libdir}` (/usr/lib64 on x86_64), `%{_sysconfdir}`, `%{_datadir}`, `%{_unitdir}`, `%{_mandir}`, `%{buildroot}`.
- **Conditions**:
  - `%if 0%{?fedora} >= 40`, `%if 0%{?rhel} == 9`, `%if 0%{?suse_version}`;
  - `%ifarch x86_64 aarch64`;
  - `%bcond_with` and `%bcond_without` (or `%bcond x 1`).

  This gives you a single `.spec` for several distributions, which is the basis of multi-distribution builds in OBS.
- **Command-line definitions and tests**: `rpmbuild --define 'dist .el9' --with tests`; `rpm --eval '%{_libdir}'`; `rpmspec -P myproject.spec` displays the spec after expansion.

## 4.4 rpmbuild Phases

| Option | Phases run | Output |
|---|---|---|
| `rpmbuild -bp` | `%prep` | prepared sources in `BUILD/` |
| `-bc` | + `%conf`, `%build` | compiled binaries |
| `-bi` | + `%install`, `%check` | populated buildroot |
| `-bl` | check of the `%files` list | report |
| `-bb` | everything, then binary packages | `RPMS/` |
| `-bs` | the SRPM only | `SRPMS/` |
| `-ba` | everything | SRPM + RPM |
| `--rebuild x.src.rpm` | installs the SRPM, then `-bb` | `RPMS/` |
| `-br` | `%generate_buildrequires` | `.buildreqs.nosrc.rpm` SRPM (dynamic build dependencies) |

![Figure 4.1: Sequence of an rpmbuild -ba run.](diagrams/fig-4-1-rpmbuild-sequence.svg)

**End-of-build checks:**

- **Files installed but not listed**: the error *Installed (but unpackaged) file(s) found* stops the build.
- **Files listed but missing**: *File not found* error.
- **Files listed in two subpackages**: warning.

**`brp-*` scripts** (*buildroot policy*): these are the automatic post-processing steps.

- `brp-strip`, `brp-compress`;
- `brp-python-bytecompile`;
- `brp-mangle-shebangs` (`#!/usr/bin/env python` is rewritten as an absolute path);
- `brp-ldconfig`;
- `check-rpaths`.

## 4.5 Subpackages, Debuginfo, and Automatic Dependencies

- **Subpackages**: `%package NAME` creates `myproject-NAME`, and `%package -n NAME` creates exactly `NAME`. Keep versions in sync with `Requires: %{name}%{?_isa} = %{version}-%{release}`. `%{?_isa}` expands to `(x86-64)`: it prevents a 32-bit package from satisfying the dependency.
- **Debuginfo**: `-debuginfo` contains `/usr/lib/debug/.build-id/xx/yyyy.debug`. `-debugsource` contains the sources in `/usr/src/debug`. They are produced automatically unless you set `%global debug_package %{nil}`.
- **Generators**: the `/usr/lib/rpm/fileattrs/*.attr` files map file patterns to generators. Examples:
  - `elf.attr`: `libc.so.6()(64bit)`, `libc.so.6(GLIBC_2.34)(64bit)`;
  - `pkgconfig.attr`: `pkgconfig(openssl) >= 3.0`;
  - `python.attr`: `python3.12dist(requests)`;
  - `script.attr`: shebang interpreters.

  You filter with `%global __requires_exclude ^libinternal\\.so.*$`. `AutoReqProv: no` disables everything (avoid it).

## 4.6 Scriptlets, Triggers, and Execution Order

Each scriptlet receives **`$1`** = the number of instances of the package installed *after* the operation: 1 for an installation, 2 for an upgrade, 0 for a removal. Scripts test `$1` to distinguish an upgrade from a removal.

![Figure 4.2: Scriptlet and trigger execution order during an upgrade (v1 to v2).](diagrams/fig-4-2-rpm-upgrade-order.svg)

- **Triggers** (`%triggerin -- otherpackage`): a script in one package that runs when *another* package is installed or removed.
- **File triggers** (`%filetriggerin -- /usr/lib64`): a script that runs once per transaction when files under a path change. This is why `ldconfig`, `glib-compile-schemas`, and `update-desktop-database` no longer run after each package.
- **Best practices**: scriptlets must be idempotent, never fail needlessly (`|| :`), never interact with the user, and use the provided macros (`%systemd_post`, `%sysusers_create_compat`, or a declared `sysusers.d` file).

## 4.7 Configuration File Algorithm

Consider three digests: **A** (file in the old package), **C** (current file on disk), **N** (file in the new package).

![Figure 4.3: Upgrade algorithm for %config files.](diagrams/fig-4-3-config-file-algorithm.svg)

When a package is removed, a modified `%config` file is preserved as `.rpmsave`.

```sh
sudo dnf install rpmdevtools rpm-build rpmlint && rpmdev-setuptree
rpmdev-newspec -t lib myproject          # spec skeleton
spectool -g -R myproject.spec            # download the Source files into SOURCES/
sudo dnf builddep myproject.spec         # install the BuildRequires
rpmbuild -ba myproject.spec
rpmspec -q --srpm --qf '%{name}-%{version}\n' myproject.spec
rpmlint myproject.spec ~/rpmbuild/RPMS/x86_64/*.rpm
rpm -qp --changelog x.rpm | head
rpmdev-bumpspec -c 'New upstream release' myproject.spec
```

# 5. Red Hat, Fedora, and SUSE Ecosystem

## 5.1 Tools

| Tool | Role |
|------|------|
| **rpmdevtools** | `rpmdev-setuptree`, `rpmdev-newspec`, `rpmdev-bumpspec`, `rpmdev-vercmp`, `spectool` |
| **rpmlint** | static analysis of specs and packages (licenses, permissions, paths, dependencies); configuration in `rpmlint.toml` |
| **mock** | builds in a clean chroot per target (`fedora-41-x86_64`, `centos-stream+epel-9-x86_64`, `rhel-9`, `opensuse-tumbleweed-x86_64`) |
| **fedpkg**, **centpkg**, **rhpkg** | dist-git client: clone, new sources, local build, mock, Koji submission, Bodhi update |
| **Koji** | official build system of Fedora and CentOS; Brew (internal Koji) for RHEL |
| **Bodhi** | update management: `updates-testing`, karma, automated tests, push to `stable` |
| **Copr** | personal repository service (the equivalent of PPAs), on-demand mock builds |
| **Packit** | upstream → downstream automation: PR builds in Copr, update proposals in dist-git, Koji, Bodhi |
| **tito** | versioning and tagging of a project whose `.spec` lives in the upstream repository, builds to Koji or Copr |
| **fedora-review** | helps review a new package (automated checklist) |
| **tmt**, **Testing Farm** | declared integration tests (fmf), run on fresh machines |
| **Koschei** | continuously rebuilds packages whose dependencies change, to detect breakage early |
| **rpminspect** | compares two builds (ABI, files, permissions, licenses); used in gating |
| **osc** | OBS client (SUSE, openSUSE), see section 8 |

## 5.2 mock: Algorithm of a Clean Build

1. Read the configuration `/etc/mock/<target>.cfg` (repositories, packages of the `buildsys-build` group, macros such as `%dist`).
2. Prepare a **bootstrap chroot** (from a container image or with the host package manager) that contains the target's `dnf`. This way you are not limited by the host's `dnf` version.
3. Install the minimal **build chroot**, or restore it from the cache (*root cache*, *bootstrap image*).
4. Install the SRPM and its `BuildRequires`. If there is a `%generate_buildrequires`, loop: generate, install, regenerate.
5. Run `rpmbuild` as an unprivileged user (`mockbuild`), inside `systemd-nspawn`, with the **network disabled** by default.
6. Copy the results and the logs (`build.log`, `root.log`, `state.log`) to `--resultdir`, then clean up.

```sh
sudo usermod -aG mock $USER
mock -r fedora-41-x86_64 --rebuild myproject-1.4.2-1.fc41.src.rpm --resultdir=out/
mock -r centos-stream+epel-9-x86_64 --buildsrpm --spec myproject.spec --sources .
mock -r fedora-rawhide-x86_64 --chain a.src.rpm b.src.rpm   # b depends on a
mock -r fedora-41-x86_64 --shell                               # debug inside the chroot
mock -r fedora-41-aarch64 --forcearch aarch64 --rebuild x.src.rpm   # via qemu-user-static
```

## 5.3 Complete Fedora Workflow

**Adding a package**:

1. Review request (*review request*) on Bugzilla, with the spec and the SRPM.
2. An experienced packager reviews it (with `fedora-review`) and sets `fedora-review+`.
3. Creation of the repository (`fedpkg request-repo`), then of the branches (`fedpkg request-branch f41`).

**Updating**:

![Figure 5.1: Updating a Fedora package, from dist-git to the stable repositories.](diagrams/fig-5-1-fedora-update.svg)

- **Rawhide**: `fedpkg build` creates a Bodhi update automatically. It goes through if the *gating* is green.
- **Side tags**: to rebuild several interdependent packages (e.g., a library and its consumers), you create a temporary tag (`fedpkg request-side-tag`). You build in it in order, then a single Bodhi update groups everything.
- **Forge**: dist-git lives on `src.fedoraproject.org` (Pagure). Fedora is migrating its forge to Forgejo (2025-2026): URLs and PR mechanisms may change.
- **EPEL**: extra packages for RHEL and derivatives, built with the same tools (branches `epel9`, `epel10`).

## 5.4 Upstream Automation with Packit

A `.packit.yaml` file in the upstream repository describes the jobs:

```yaml
specfile_path: myproject.spec
upstream_package_name: myproject
downstream_package_name: myproject
jobs:
  - job: copr_build           # every pull request: Copr build + tests
    trigger: pull_request
    targets: [fedora-all, epel-9]
  - job: tests
    trigger: pull_request
    targets: [fedora-all]
  - job: propose_downstream   # every upstream release: PR in dist-git
    trigger: release
    dist_git_branches: [fedora-all]
  - job: koji_build           # after the dist-git PR is merged
    trigger: commit
    dist_git_branches: [fedora-all]
  - job: bodhi_update
    trigger: commit
    dist_git_branches: [fedora-branched]
```

## 5.5 CentOS Stream, RHEL, and Rebuilds

- **CentOS Stream** is the development branch of the next RHEL minor release:
    - the sources live at `gitlab.com/redhat/centos-stream/rpms/<package>`;
    - contributions go through *merge requests*;
    - builds run in the CentOS Koji (`centpkg build`);
    - validation goes through *gating* tests;
    - outputs are published in the Stream composes.
- **RHEL**: Red Hat rebuilds in its internal Koji (Brew). Outputs go through *errata* (RHSA, RHBA, RHEA), are signed with the Red Hat keys, and are published on the CDN.
- **Rebuilds**: Rocky Linux (**Peridot** build system), AlmaLinux (**ALBS**), and Oracle Linux rebuild from the available sources. AlmaLinux targets binary (ABI) compatibility with RHEL; Rocky targets exact compatibility (*bug-for-bug*).
- **In the enterprise**: the common pattern is the following.
    1. The `.spec` lives in the application repository (or in a packaging repository).
    2. CI builds with mock for each target (`el8`, `el9`, `el10`).
    3. `rpmsign` signs, then `createrepo_c` publishes.
    4. Pulp, Satellite, or Artifactory handle promotion per environment (section 13).

## 5.6 SUSE and openSUSE

- **Build**: everything is built in **OBS** (`build.opensuse.org`, `build.suse.de` internally).
- **openSUSE**: Tumbleweed development goes through *submit requests* (SR). A package from a development project (`devel:languages:python`) is submitted to `openSUSE:Factory`.
- **Validation**: each SR goes through automated checks (*legal review* of licenses, rpmlint, build in a *staging project*), then **openQA** system tests. Snapshots are published only if openQA is green.
- **SUSE RPM specifics**:
    - `%suse_version`;
    - a separate `.changes` file instead of `%changelog`;
    - `_service` files to fetch and vendor the sources;
    - `%fdupes`, `%set_permissions`;
    - KMP packages for kernel modules.

```sh
fedpkg clone myproject && cd myproject
fedpkg switch-branch f41
fedpkg sources; fedpkg prep; fedpkg local; fedpkg mockbuild
fedpkg scratch-build --srpm            # throwaway Koji build
fedpkg build; fedpkg update --type=bugfix --notes 'Fix X'
koji list-tagged f41-updates-candidate myproject
koji buildinfo myproject-1.5.0-1.fc41
copr-cli create my-repo --chroot fedora-41-x86_64 --chroot epel-9-x86_64
copr-cli build my-repo myproject-1.5.0-1.src.rpm
packit build in-copr                   # from the upstream repository
tito tag && tito release copr
```

# 6. DEB in Detail

## 6.1 The debian/ Directory

```text
myproject-1.4.2/
├── (upstream sources)
└── debian/
    ├── control               source package + one paragraph per binary package
    ├── rules                 executable Makefile (targets clean, build, binary...)
    ├── changelog             history; the 1st entry gives the version and target distribution
    ├── copyright             licenses in DEP-5 format (machine-readable)
    ├── source/format         "3.0 (quilt)" or "3.0 (native)"
    ├── source/options        dpkg-source options (extend-diff-ignore...)
    ├── patches/              patches (DEP-3 headers) + series file
    ├── watch                 where to find new upstream versions (uscan)
    ├── upstream/signing-key.asc   key used to verify the tarballs (uscan)
    ├── myproject.install     files to place in the myproject package
    ├── libmyproject1.install, libmyproject-dev.install
    ├── libmyproject1.symbols exported symbols and minimum version
    ├── myproject.service     systemd unit (dh_installsystemd)
    ├── myproject.postinst    custom script (#DEBHELPER# is replaced in it)
    ├── tests/control         autopkgtest tests (DEP-8)
    ├── gbp.conf              git-buildpackage configuration
    └── salsa-ci.yml          Salsa CI pipeline
```

**debian/control**

```text
Source: myproject
Section: utils
Priority: optional
Maintainer: Packaging Team <packaging@example.org>
Build-Depends: debhelper-compat (= 13), cmake, pkgconf, libssl-dev
Standards-Version: 4.7.0
Rules-Requires-Root: no
Homepage: https://example.org/myproject
Vcs-Git: https://salsa.debian.org/debian/myproject.git

Package: myproject
Architecture: any
Depends: ${shlibs:Depends}, ${misc:Depends}, libmyproject1 (= ${binary:Version})
Description: packaging demonstration tool
 Long description, indented by one space.

Package: libmyproject1
Architecture: any
Multi-Arch: same
Section: libs
Depends: ${shlibs:Depends}, ${misc:Depends}
Description: shared library for myproject

Package: libmyproject-dev
Architecture: any
Multi-Arch: same
Section: libdevel
Depends: libmyproject1 (= ${binary:Version}), ${misc:Depends}
Description: development files for myproject
```

**debian/rules** (with debhelper, all the work is delegated to `dh`):

```make
#!/usr/bin/make -f
export DEB_BUILD_MAINT_OPTIONS = hardening=+all
export DEB_CFLAGS_MAINT_APPEND = -Wall

%:
	dh $@

override_dh_auto_configure:
	dh_auto_configure -- -DBUILD_TESTING=ON

override_dh_auto_test:
ifeq (,$(filter nocheck,$(DEB_BUILD_OPTIONS)))
	dh_auto_test
endif
```

**debian/changelog** (edited with `dch`): the format is strict, because the package version and the target distribution are read from here.

```text
myproject (1.4.2-1) unstable; urgency=medium

  * New upstream release.
  * d/patches: refresh 0001-config-path.patch.

 -- Packaging Team <packaging@example.org>  Wed, 03 Dec 2026 10:00:00 +0100
```

## 6.2 dpkg-buildpackage Step by Step

![Figure 6.1: dpkg-buildpackage step by step.](diagrams/fig-6-1-dpkg-buildpackage.svg)

| Option | Produces |
|--------|----------|
| `-S` | source package only (`.dsc`, `.debian.tar.xz`, `_source.changes`): what you upload to Launchpad or to the archive |
| `-b` | all binaries, no source |
| `-B` | architecture-dependent binaries (`Architecture: any`) |
| `-A` | architecture-independent binaries (`Architecture: all`) |
| (none) | source + binaries |
| `-us -uc` | do not sign the source and the changes |
| `-P<profile>`, `DEB_BUILD_OPTIONS=nocheck parallel=8` | build profiles (`nocheck`, `nodoc`, `stage1`), options |
| `-a arm64` / `--host-arch` | cross-compilation (requires multiarch and `crossbuild-essential-arm64`) |

## 6.3 The dh Sequence

`dh $@` runs a sequence of `dh_*` commands. Each one can be replaced by an `override_dh_xxx` target, or complemented by `execute_before_dh_xxx` and `execute_after_dh_xxx`. The compatibility level (`debhelper-compat (= 13)`) sets the default behaviors.

| Target | Commands (main ones) |
|--------|----------------------|
| `clean` | `dh_testdir`, `dh_auto_clean`, `dh_autoreconf_clean`, `dh_clean` |
| `build` | `dh_testdir`, `dh_update_autotools_config`, `dh_autoreconf`, `dh_auto_configure`, `dh_auto_build`, `dh_auto_test` |
| `binary` (installation) | `dh_testroot`, `dh_prep`, `dh_auto_install` (into `debian/tmp`), `dh_install` (split according to `*.install`), `dh_missing` (forgotten files) |
| `binary` (integration) | `dh_installdocs`, `dh_installchangelogs`, `dh_installman`, `dh_installsystemd`, `dh_installsysusers`, `dh_installtmpfiles`, `dh_installinit`, `dh_installlogrotate`, `dh_installdebconf`, `dh_lintian`, `dh_icons`, `dh_perl`, `dh_link` |
| `binary` (normalization) | `dh_strip_nondeterminism`, `dh_compress`, `dh_fixperms`, `dh_dwz`, `dh_strip` (→ `-dbgsym` packages) |
| `binary` (metadata) | `dh_makeshlibs` (shlibs, symbols, ldconfig trigger), `dh_shlibdeps` (→ `${shlibs:Depends}`), `dh_installdeb` (scripts, conffiles), `dh_gencontrol`, `dh_md5sums`, `dh_builddeb` |

*Add-ons* (`dh --with python3`, `dh-sequence-python3` in Build-Depends) insert their own commands: `dh_python3`, `dh_golang`, `dh_cargo`, `dh_nodejs`, etc. To see the effective sequence: `dh binary --no-act`.

## 6.4 Source Formats and Patches

| Format | Contents | Use |
|--------|----------|-----|
| **3.0 (quilt)** | `myproject_1.4.2.orig.tar.gz` (+ `.asc`) + `myproject_1.4.2-1.debian.tar.xz` + `.dsc` | general case: pristine upstream sources, changes in `debian/patches` |
| **3.0 (native)** | a single archive `myproject_1.4.2.tar.xz` | software developed for Debian, or internal enterprise packages |
| **1.0** | `.orig.tar.gz` + `.diff.gz` | legacy |
| **3.0 (git)** | Git bundle | experimental, rarely used |

Patches are managed with `quilt`, or better with `gbp pq`: the *patch-queue* branch is converted into `debian/patches/*.patch` files. Each patch carries a **DEP-3** header (`Description`, `Origin`, `Bug`, `Forwarded`, `Last-Update`).

## 6.5 Libraries: shlibs, symbols, and the dpkg-shlibdeps Algorithm

- **symbols file**: `debian/libmyproject1.symbols` lists each exported symbol with the first package version that provides it (`myproject_init@Base 1.2.0`). `dpkg-gensymbols` compares at build time and **fails** if a symbol disappears, which reveals an ABI break.
- **Package name**: it carries the soname (`libmyproject1` for `libmyproject.so.1`). A soname change requires a new package (`libmyproject2`) and a **transition**: rebuilding all the dependents.
- **dpkg-shlibdeps**, for each ELF binary in the package:
    1. Read the `NEEDED` entries (`readelf -d`) and the imported symbols.
    2. Find the library in the search path and the package that provides it (`dpkg -S`).
    3. Read its `symbols` file and take, for each symbol used, the minimum version. The maximum of these minimums gives the constraint, e.g., `libc6 (>= 2.34)`. Without a symbols file, it uses `shlibs`.
    4. Produce the `${shlibs:Depends}` substitution in `debian/<package>.substvars`.

## 6.6 Maintainer Scripts and the dpkg Algorithm

The four scripts receive an **action** as their first argument. Upgrade from `v1` to `v2`:

![Figure 6.2: Order of maintainer script calls during an upgrade from v1 to v2.](diagrams/fig-6-2-dpkg-upgrade.svg)

| Operation | Calls |
|-----------|-------|
| Installation | `preinst install` → unpacking → `postinst configure` (no version) |
| Removal | `prerm remove` → removal of the files (conffiles kept) → `postrm remove` |
| Purge | after removal: removal of the conffiles → `postrm purge` |
| Failure | `postinst abort-upgrade`, `preinst abort-upgrade`... (reverse unwinding) |

The `dh_*` calls insert their fragments in place of `#DEBHELPER#`: enabling systemd units, `deb-systemd-invoke restart`, creating system users.

**dpkg triggers**: a package declares an interest in a path (`interest-noawait /usr/share/man`), and the packages that modify this path activate it. Its `postinst triggered` then runs only once: `man-db`, `ldconfig` via `libc-bin`, `update-initramfs`.

**Conffiles**: dpkg applies the same three-checksum reasoning as RPM (section 4.7), but **asks the user** if both the local file and the new one have changed. The options `--force-confold`, `--force-confnew`, and `--force-confdef` answer automatically. You then get `.dpkg-dist` (new version, not installed) or `.dpkg-old` (old version, replaced). For a configuration generated by a script, use `ucf` and **debconf** questions.

```sh
sudo apt install build-essential devscripts debhelper dh-make lintian quilt
dh_make --createorig -s -p myproject_1.4.2       # debian/ skeleton
dch -v 1.4.2-1 'New upstream release.'           # changelog entry
mk-build-deps -i -r debian/control               # installs the Build-Depends
dpkg-buildpackage -us -uc -b                     # local binary build
debuild -S -sa                                   # signed source for upload
lintian -EvIL +pedantic ../myproject_1.4.2-1_amd64.changes
dpkg-gensymbols -plibmyproject1 -Pdebian/libmyproject1 -O   # generates a symbols file
uscan --verbose --download-current-version       # upstream tracking via debian/watch
debdiff old.dsc new.dsc
```

# 7. Debian and Ubuntu Ecosystem

## 7.1 Tools

| Tool | Role |
|------|------|
| **sbuild** | clean build in a chroot. The `unshare` mode is recommended today (no root, throwaway chroot from a tarball). The `schroot` mode is legacy. sbuild is used by the Debian and Launchpad buildds. |
| **pbuilder**, **cowbuilder** | another clean build tool (base tarball or copy-on-write copy); `pdebuild` from the source tree |
| **git-buildpackage** (gbp) | packaging in Git: upstream import, `pristine-tar`, patch queues, tags, build |
| **devscripts** | `debuild`, `dch`, `uscan`, `debdiff`, `debsign`, `mk-build-deps`, `dget`, `wrap-and-sort` |
| **lintian** | analysis of packages and of the `.changes` against the Debian Policy (hundreds of tags) |
| **autopkgtest** | DEP-8 integration tests on the installed package (`debian/tests/control`), in a container, a VM, or a chroot; run by **debci** |
| **piuparts** | tests installation, upgrade, and purge in a chroot (leftover files, failing scripts) |
| **blhc** | checks in the build log that the hardening flags were actually passed |
| **dput**, **dupload** | upload of the signed source package to the archive or to a PPA |
| **dak** | *Debian Archive Kit*: processing of uploads, NEW queue, archive publication |
| **wanna-build**, **buildd** | dispatching of builds per architecture, and the build machines |
| **britney2** | migration from `unstable` to `testing` |
| **Salsa CI** | standard GitLab pipeline for packages hosted on salsa.debian.org |

## 7.2 git-buildpackage: DEP-14 Layout

```text
package Git repository
├── branch upstream/latest         imported upstream sources (one per version, tag upstream/1.4.2)
├── branch pristine-tar            data to recreate the upstream tarball bit for bit
├── branch debian/latest           upstream + debian/ directory (tags debian/1.4.2-1)
└── branch patch-queue/debian/latest   temporary: patches as commits (gbp pq)
```

```sh
gbp clone https://salsa.debian.org/debian/myproject.git
gbp import-orig --uscan                 # new upstream version: download, verify, import, merge
gbp pq import; (edit, git commit); gbp pq export   # manage the patches
gbp dch --release --commit              # changelog from the Git commits
gbp buildpackage --git-builder='sbuild -d unstable --source-only-changes'
gbp tag; git push --all; git push --tags
```

## 7.3 Clean Build with sbuild

1. Create the chroot tarball once: `mmdebstrap unstable ~/.cache/sbuild/unstable-amd64.tar.zst`.
2. For each build, sbuild extracts the tarball into a throwaway user namespace (*unshare*).
3. It installs `build-essential` and the `Build-Depends`, through a resolver (apt or aspcud).
4. It runs `dpkg-buildpackage` as an unprivileged user, without network access.
5. It can then run lintian, autopkgtest, and piuparts (`--run-lintian`, `--run-autopkgtest`, `--run-piuparts`).
6. It produces the `.deb`, `.buildinfo`, `.changes` files and the `.build` log.

```sh
sudo apt install sbuild mmdebstrap uidmap
mkdir -p ~/.cache/sbuild && mmdebstrap --variant=buildd unstable ~/.cache/sbuild/unstable-amd64.tar.zst
sbuild --chroot-mode=unshare -d unstable --arch-all --source --run-lintian myproject_1.4.2-1.dsc
sbuild --chroot-mode=unshare -d bookworm --extra-repository='deb http://deb.debian.org/debian bookworm-backports main' .
sudo pbuilder create --distribution bookworm && pdebuild      # pbuilder alternative
```

## 7.4 From the Maintainer's Repository to Debian Stable

**Upload rights**:

- **Debian Developer** (DD): all packages.
- **Debian Maintainer** (DM): the packages they are authorized for.
- **Other contributors**: they publish on **mentors.debian.net** and look for a *sponsor* (a DD) who reviews, signs, and uploads.

**New package**: it first goes through the **NEW queue**, where the FTP masters check the copyright, the licenses, and the naming.

![Figure 7.1: From the maintainer's upload to migration into testing.](diagrams/fig-7-1-debian-upload-to-testing.svg)

**britney2 rules** (simplified):

- **Minimum age**: 2, 5, or 10 days depending on the `urgency` field. It is reduced if the autopkgtests pass, and extended during a freeze.
- **Build**: the package must be built on all the architectures where it was already built.
- **Installability**: it must not make any package in testing uninstallable.
- **Bugs**: it must not have more release-critical (RC) bugs than the version in testing.
- **Tests**: no autopkgtest regression.
- **Transitions**: a library transition makes a whole group migrate together.

Binaries uploaded by the maintainer do not migrate: a **source-only** upload is required, and the binaries are rebuilt by the buildds.

**After the release**:

- **stable**: fixes via `proposed-updates`, acceptance by the *Stable Release* team, then a *point release* (12.x).
- **Security**: `security.debian.org`, security team, versions `+deb12u1`.
- **Backports**: `bookworm-backports` (`~bpo12+1`).

## 7.5 Ubuntu and Launchpad

**Launchpad** hosts the Ubuntu archive, the PPAs, the git-ubuntu repositories, the bugs, and the build farms. Users upload **only source packages**. Launchpad builds the binaries for each architecture and signs the repository.

- **PPA** (*Personal Package Archive*): `dput ppa:user/name myproject_1.4.2-1~ppa1_source.changes`. Each PPA has its own signing key. It targets a series (`noble`, `plucky`) given in the changelog. You often build one version per series, e.g., `1.4.2-1~ubuntu24.04.1`.
- **Synchronization with Debian**: at the start of each cycle, packages are synchronized from Debian unstable. Packages modified by Ubuntu (`-1ubuntu1`) are merged (*merges*) by hand. The version `-0ubuntu1` denotes an Ubuntu-specific package.
- **git-ubuntu**: an imported Git view of the whole archive (`git ubuntu clone myproject`). It is the basis for change proposals reviewed on Launchpad.
- **Rights**: *core-dev* (everything), *MOTU* (universe), *uploaders* per package or package set. Other contributors go through a sponsor.
- **Archive pockets**:
    - `release` is frozen at release time;
    - `-proposed` is the staging area;
    - `-updates` receives bug fixes;
    - `-security` receives security fixes (built in a private PPA);
    - `-backports` receives new versions.
- **proposed-migration**: Ubuntu also uses britney. Every upload lands in `-proposed` and migrates only after successful builds, installability, and autopkgtests without regression (autopkgtest.ubuntu.com).

**SRU** (*Stable Release Update*): the process for modifying a released version.

![Figure 7.2: Stable Release Update (SRU) process for Ubuntu noble.](diagrams/fig-7-2-ubuntu-sru.svg)

*Phased updates* roll the update out to an increasing percentage of machines. The rollout is halted if crash reports (errors.ubuntu.com) increase.

```sh
sudo apt install ubuntu-dev-tools                # pull-lp-source, backportpackage, requestsync, mk-sbuild
pull-lp-source myproject noble                   # fetches the Ubuntu source
mk-sbuild noble                                  # sbuild chroot for an Ubuntu series
debuild -S -sa -k<KEYID>                         # signed source
dput ppa:me/tools ../myproject_1.4.2-1~ppa1_source.changes
backportpackage -d jammy -u ppa:me/tools myproject_1.4.2-1.dsc
sudo add-apt-repository ppa:me/tools             # client side
rmadison myproject                               # versions in all Debian suites
rmadison -u ubuntu myproject
```

# 8. Open Build Service (OBS) and OBS Light

**OBS** (developed by SUSE, free software) is the only general-purpose build system that builds, **from a single project**, packages for several distributions and architectures:

- RPM for openSUSE, SLES, Fedora, RHEL, and derivatives;
- DEB for Debian and Ubuntu;
- pacman for Arch;
- KIWI and mkosi images, containers, Flatpak, AppImage.

It then publishes ready-to-use signed repositories. The public instance `build.opensuse.org` builds openSUSE and hosts thousands of third-party projects. Companies install it in-house (OBS appliance).

## 8.1 Architecture

![Figure 8.1: Open Build Service architecture.](diagrams/fig-8-1-obs-architecture.svg)

## 8.2 Concepts

| Concept | Description |
|---------|-------------|
| **Project** | namespace (`home:me`, `devel:tools`, `MyCompany:Product:1.0`) with its own permissions, repositories, and configuration |
| **Package** | a source directory in the project: `.spec` and/or `.dsc` and `debian.*`, `PKGBUILD`, `.kiwi`, `Dockerfile`, tarballs, `_service` |
| **Repository** | a build target: a path to a base (`openSUSE:Factory/standard`, `Debian:12/standard`, `Fedora:41/standard`) and a list of architectures |
| **prjconf** | project configuration, read by the build script: RPM macros, `Preinstall`, `Support`, `Prefer`, `Substitute`, `Ignore`, `Repotype: rpm-md debian` |
| **Link** (`_link`) | package derived from another one, with differences applied; the basis of *branching* |
| **Aggregate** (`_aggregate`) | reuse binaries from another project without rebuilding them |
| **Request** | change request between projects (*submit request*, *delete*, *maintainer*), reviewed by the maintainers or by automated "reviewers" |
| **Service** (`_service`) | automatic fetching or transformation of sources: `obs_scm` (Git), `tar_scm`, `download_files`, `set_version`, `recompress`, `go_modules`, `cargo_vendor`, `node_modules` |
| **Maintenance** | maintenance projects and *incidents* for updates to released products (openSUSE Leap, SLE) |

## 8.3 Scheduler Algorithm

Each `bs_sched` handles one architecture and re-evaluates a repository on every event (source changed, binary of a dependency published, configuration changed):

1. **Build dependencies**: for each package in the repository, compute the build dependencies from the spec (or from `debian/control`), the prjconf, and the base repositories. The possible states are:
    - `unresolvable` if a dependency is missing;
    - `blocked` if a dependency is itself being built;
    - `excluded` if the package is excluded for this architecture.
2. **Order**: sort the packages according to the dependency graph. Cycles are broken according to the prjconf.
3. **Rebuild decision**: a package is rebuilt if its source changed, or if a dependency changed. The `rebuild` mode (`transitive`, `direct`, `local`) determines how far the cascade goes.
4. **Dispatch**: send the `scheduled` jobs to the dispatcher, which picks a worker of the right architecture (with enough memory and disk, `_constraints`).
5. **Result comparison**: `build-compare` compares the new binary with the previous one, ignoring the release and timestamps. If it is identical, it is not republished and the cascade stops.
6. **Publication**: when the repository has nothing left to build (or according to the publication policy), it is published and signed.

## 8.4 Workflow with osc

![Figure 8.2: Contribution workflow with osc, from a branch to openSUSE:Factory.](diagrams/fig-8-2-osc-workflow.svg)

**Local build identical to the server**: `osc build` uses the same `build` script as the workers. It downloads the same dependencies from the server and builds in a chroot or in KVM.

## 8.5 A Single Project, RPM and DEB

To also build DEBs, you add to the package:

- either a `.dsc` and a `debian.tar.xz` archive;
- or `debian.control`, `debian.rules`, `debian.changelog`, etc. files, which **debtransform** assembles into a Debian source package at build time.

The project repositories point to `Debian_12`, `xUbuntu_24.04`, `Fedora_41`, `openSUSE_Tumbleweed`, `RHEL_9`... OBS then publishes one repository per target (e.g., `download.opensuse.org/repositories/home:/me/xUbuntu_24.04/`), with a signed `Release` or `repomd.xml.asc`.

```xml
<!-- project meta (osc meta prj -e home:me) -->
<project name="home:me">
  <title>Internal tools</title>
  <repository name="openSUSE_Tumbleweed">
    <path project="openSUSE:Factory" repository="snapshot"/>
    <arch>x86_64</arch><arch>aarch64</arch>
  </repository>
  <repository name="Fedora_41">
    <path project="Fedora:41" repository="update"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="xUbuntu_24.04">
    <path project="Ubuntu:24.04" repository="universe"/>
    <arch>x86_64</arch>
  </repository>
</project>
```

```xml
<!-- _service: version from Git, tarball, Go vendoring -->
<services>
  <service name="obs_scm">
    <param name="url">https://git.example.org/myproject.git</param>
    <param name="scm">git</param>
    <param name="revision">v1.4.2</param>
    <param name="versionformat">@PARENT_TAG@</param>
    <param name="versionrewrite-pattern">v(.*)</param>
  </service>
  <service name="tar" mode="buildtime"/>
  <service name="recompress" mode="buildtime"><param name="compression">zst</param><param name="file">*.tar</param></service>
  <service name="set_version" mode="buildtime"/>
</services>
```

```sh
osc -A https://api.opensuse.org ls home:me
osc mkpac myproject && cd myproject          # inside a working copy of the project
osc add myproject.spec myproject-1.4.2.tar.gz && osc commit -m 'Version 1.4.2'
osc build openSUSE_Tumbleweed x86_64 myproject.spec    # identical local build
osc build xUbuntu_24.04 x86_64 myproject.dsc
osc results; osc buildlog openSUSE_Tumbleweed x86_64
osc service manualrun                        # runs the services locally
osc rebuild home:me myproject; osc prjresults
osc sr devel:tools myproject -m 'Update to 1.4.2'
osc meta prjconf -e home:me                  # macros, Prefer, Substitute
```

## 8.6 OBS Light and Other Variants

- **OBS Light**: a tool developed around 2011-2013 in the MeeGo/Tizen ecosystem (Intel and the community).
    - **Goal**: simplify the use of OBS for embedded platform developers.
    - **Features**: a graphical interface and a command line (`obslight`, `obslightgui`) on top of osc, to fetch a project, create an identical local chroot (*project filesystem*), modify, rebuild, generate the patches, and send them back to the server. It also added image creation (MIC) and a preconfigured OBS appliance.
    - **Status**: the project is no longer maintained. Tizen moved to **GBS** (*Git Build System*: `gbs build`, local builds from Git with the same dependencies as the server). Today, `osc build`, `osc chroot`, and `osc shell` cover most of these needs.
    - **To be verified**: this historical information comes from memory.
- **OBS in the enterprise**: the OBS appliance (KIWI image) is installed on premises. It is connected to the public instance through the *interconnect* (use `openSUSE.org:openSUSE:Factory` as a base without copying everything). It integrates with GitLab or GitHub through the OBS SCM/CI *workflows* (`.obs/workflows.yml`: one build per PR, one temporary *branch* per PR).
- **Alternatives of the same kind**: Koji (Fedora), Launchpad (Ubuntu), Copr (personal), **Pulp** (repository management, no build), **Mock + CI** in-house. OBS remains the most versatile for targeting several distribution families.

# 9. Other Distributions

## 9.1 Arch Linux: PKGBUILD and makepkg

A PKGBUILD is a bash script that defines variables and functions. makepkg runs it in this order: download and verification, `prepare()`, `pkgver()`, `build()`, `check()`, `package()` (with `$pkgdir` = DESTDIR), then package creation and signing.

```sh
# Maintainer: Packaging Team <packaging@example.org>
pkgname=myproject
pkgver=1.4.2
pkgrel=1
pkgdesc='Packaging demonstration tool'
arch=('x86_64' 'aarch64')
url='https://example.org/myproject'
license=('MIT')
depends=('openssl')
makedepends=('cmake')
backup=('etc/myproject.conf')
source=("$url/releases/$pkgname-$pkgver.tar.gz"{,.asc})
sha256sums=('<checksum>' 'SKIP')
validpgpkeys=('<upstream key fingerprint>')

build() {
    cmake -B build -S "$pkgname-$pkgver" -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=None
    cmake --build build
}
check() { ctest --test-dir build --output-on-failure; }
package() { DESTDIR="$pkgdir" cmake --install build; install -Dm644 "$pkgname-$pkgver/LICENSE" -t "$pkgdir/usr/share/licenses/$pkgname"; }
```

**Official workflow:**

1. The packaging sources live in Arch's GitLab (`gitlab.archlinux.org/archlinux/packaging/packages/<name>`).
2. The `pkgctl` tool (devtools) clones, bumps the version, and builds in a clean chroot (`pkgctl build`, or `extra-x86_64-build`).
3. It checks with `namcap`, signs (with the packager's personal key, certified by the `archlinux-keyring` keyring), and publishes (`pkgctl release`, `pkgctl db update`).
4. The package lands in `extra-testing` or `core-testing`, then moves to stable after validation (*signoffs*).

**AUR** (*Arch User Repository*): one Git repository per package, containing **only** the PKGBUILD and `.SRCINFO`. Users build the package themselves (`makepkg -si`, or a helper such as `paru` or `yay`). No binaries are provided, and the PKGBUILD must be read before running it.

```sh
makepkg -s; makepkg -si; makepkg --printsrcinfo > .SRCINFO
updpkgsums; namcap PKGBUILD *.pkg.tar.zst
pkgctl repo clone myproject && pkgctl build
repo-add myrepo.db.tar.zst *.pkg.tar.zst           # personal pacman repository
```

## 9.2 Alpine: APKBUILD and abuild

```sh
# Contributor: Packaging Team <packaging@example.org>
pkgname=myproject
pkgver=1.4.2
pkgrel=0
pkgdesc="Packaging demonstration tool"
url="https://example.org/myproject"
arch="all"
license="MIT"
depends_dev="openssl-dev"
makedepends="cmake samurai $depends_dev"
subpackages="$pkgname-dev $pkgname-doc"
source="$pkgname-$pkgver.tar.gz::https://example.org/myproject/releases/$pkgname-$pkgver.tar.gz"

build() { cmake -B build -G Ninja -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=MinSizeRel; cmake --build build; }
check() { ctest --test-dir build; }
package() { DESTDIR="$pkgdir" cmake --install build; }
sha512sums="<checksum>  myproject-1.4.2.tar.gz"
```

- **Construction**: `abuild -r` installs the dependencies, builds against musl, splits the subpackages (`dev()` and `doc()` functions by default), and signs with the key from `abuild-keygen`.
- **Submission**: through a merge request on `gitlab.alpinelinux.org/alpine/aports`, into `testing`, `community`, or `main`.
- **Build**: the Alpine *builders* build for each architecture, and GitLab CI builds every merge request.

```sh
abuild-keygen -a -i; abuild checksum; abuild -r
apk add --allow-untrusted ~/packages/main/x86_64/myproject-1.4.2-r0.apk
```

## 9.3 Gentoo: ebuild and Portage

Gentoo is a source distribution: the **ebuild** (bash, with reusable *eclasses* such as `cmake`, `meson`, `cargo`, `python-r1`, `systemd`) is run **on the user's machine** by `emerge`. **USE flags** enable or disable features at compile time.

**Phases**: `pkg_setup`, `src_unpack`, `src_prepare`, `src_configure`, `src_compile`, `src_test`, `src_install` (into `${D}`), `pkg_preinst`, `pkg_postinst`.

**Binaries**: binary packages (GPKG format, signed) can be produced with `--buildpkg` and served by a *binhost*. Gentoo also publishes an official binhost.

```sh
ebuild myproject-1.4.2.ebuild manifest clean test install
emerge --ask =app-misc/myproject-1.4.2
pkgcheck scan; pkgdev commit                     # quality check and commit to ::gentoo
```

## 9.4 NixOS and Guix: Functional Packaging

- **Pure derivation**: a package is a pure function of its inputs (sources, dependencies, build script), evaluated into a **derivation**. The result is stored in `/nix/store/<hash>-name-version`, where the hash depends on all the inputs.
- **Consequences**:
  - several versions coexist;
  - no dependency conflicts;
  - atomic rollback;
  - builds isolated by default (sandbox without network, except for *fixed-output derivations*, whose hash is known in advance).
- **Phases**: `stdenv.mkDerivation` provides the standard phases (`unpackPhase`, `patchPhase`, `configurePhase`, `buildPhase`, `checkPhase`, `installPhase`, `fixupPhase`). Specialized *builders* exist: `buildGoModule`, `buildRustPackage`, `buildPythonPackage`.
- **Distribution**: the **Hydra** server builds nixpkgs and feeds the binary cache (`cache.nixos.org`), with ed25519 signatures. The client downloads the binary if its hash is in the cache; otherwise, it builds locally.
- **Guix**: same model in Scheme (Guile), **Cuirass** build server, with an emphasis on the *bootstrappable build* (bootstrapping from a minimal binary seed).

```nix
{ lib, stdenv, fetchurl, cmake, openssl }:
stdenv.mkDerivation (finalAttrs: {
  pname = "myproject";
  version = "1.4.2";
  src = fetchurl {
    url = "https://example.org/myproject/releases/myproject-${finalAttrs.version}.tar.gz";
    hash = "sha256-...";
  };
  nativeBuildInputs = [ cmake ];
  buildInputs = [ openssl ];
  doCheck = true;
  meta = { license = lib.licenses.mit; platforms = lib.platforms.linux; };
})
```

```sh
nix-build -E 'with import <nixpkgs> {}; callPackage ./default.nix {}'
nix build .#myproject; nix flake check
guix build -f myproject.scm
```

## 9.5 Void, Slackware, and Others

| Distribution | Recipe | Tool | Distinctive feature |
|---|---|---|---|
| **Void** | `srcpkgs/<name>/template` | `xbps-src` (`masterdir` chroot), `xbps-install` | native cross-compilation (`-a aarch64`), glibc or musl |
| **Slackware** | `.SlackBuild` (shell script) | `makepkg`, `installpkg`, `upgradepkg` | `.txz` packages without dependency management; SlackBuilds.org for third-party software |
| **Mageia, OpenMandriva** | `.spec` | `bm`, `iurt`, `urpmi`, `dnf` (OpenMandriva) | RPM, in-house build systems |
| **Solus** | `package.yml` | `ypkg`, `eopkg` | declarative YAML format |
| **Clear Linux** | `.spec` generated by `autospec` | `mixer` (bundles) | discontinued by Intel in 2025 |
| **Photon OS, Azure Linux** | `.spec` | in-house toolkit (containers) | cloud- and container-oriented RPM distributions |

## 9.6 Embedded: Yocto/BitBake and Buildroot

**Yocto Project / OpenEmbedded**: you do not build isolated packages, but **an entire distribution** for a target (BSP), from **BitBake recipes** (`.bb`, `.bbappend`) organized in *layers*.

- **Tasks** of each recipe: `do_fetch`, `do_unpack`, `do_patch`, `do_configure`, `do_compile`, `do_install`, `do_package`, `do_package_write_rpm` / `_deb` / `_ipk`, `do_populate_sysroot`.
- **Package format**: selected by `PACKAGE_CLASSES = "package_rpm"` (or `package_deb`, `package_ipk`). The format is used to assemble the image (`do_rootfs`) and to create an update *feed* (`bitbake package-index`).
- **Cache**: the *sstate cache* reuses the results of a task if its inputs (signature hash) have not changed.
- **Compliance**: Yocto produces SPDX SBOMs (`INHERIT += "create-spdx"`, SPDX 3.0 by default since 5.1) and license manifests.

```sh
source oe-init-build-env
bitbake-layers create-layer ../meta-myproject && bitbake-layers add-layer ../meta-myproject
recipetool create -o myproject_1.4.2.bb https://example.org/myproject/releases/myproject-1.4.2.tar.gz
bitbake myproject; bitbake -c devshell myproject; bitbake core-image-minimal
devtool modify myproject; devtool build myproject; devtool finish myproject ../meta-myproject
```

**Buildroot**: a simpler system (Kconfig + Makefiles). Each package has a `Config.in` and a `.mk` that call infrastructures (`generic-package`, `autotools-package`, `cmake-package`). It produces a complete filesystem image, **without** a package manager on the target.

**OpenWrt**: SDK and one Makefile per package; `.ipk` packages managed by `opkg` (apk v3 in recent releases).

## 9.7 Recipe Comparison

| Distribution | Recipe | Isolated build | Signing | Where the recipe lives |
|---|---|---|---|---|
| Fedora, RHEL | `.spec` | mock (Koji) | signed RPM (sigul) | dist-git |
| openSUSE, SLE | `.spec` + `.changes` + `_service` | OBS (KVM) | signed RPMs and repository (obs-signd) | OBS |
| Debian | `debian/` | sbuild (buildd) | signed `.changes` and Release | Salsa (Git) + archive |
| Ubuntu | `debian/` | Launchpad | signed Release | Launchpad (git-ubuntu) |
| Arch | PKGBUILD | devtools chroot | signed package (`.sig`) | Arch GitLab |
| Alpine | APKBUILD | builders + CI | signed index and package | aports (GitLab) |
| Gentoo | ebuild | Portage sandbox on the user's machine | signed Manifest, GPKG | `::gentoo` repository |
| NixOS | Nix expression | Nix sandbox (Hydra) | signed binary cache | nixpkgs (GitHub) |
| Yocto | `.bb` | BitBake (pseudo, sysroots) | signed feed (optional) | Git layers |

# 10. Multi-Format Tools and Universal Formats

Native tools (rpmbuild, dpkg-buildpackage) produce packages that comply with distribution policies. However, they assume one recipe per family. For **enterprise software** distributed across several distributions, two other approaches exist:

- **Generate several formats from a single description**;
- **Ship a universal format** that is independent of the distribution.

## 10.1 Multi-Format Generators

| Tool | Input | Outputs | Strengths | Limitations |
|---|---|---|---|---|
| **nfpm** (Go) | declarative `nfpm.yaml` | deb, rpm, apk, archlinux, ipk | single binary, no dependencies, built-in signing (rpm, deb via debsigs, apk), ideal in CI | does not compile: packages files that are already built |
| **fpm** (Ruby) | directory, gem, pip, npm, deb, rpm, tar... | deb, rpm, apk, pacman, freebsd, osxpkg, sh, tar, zip | converts almost anything into almost anything | Ruby dependency, approximate metadata |
| **GoReleaser** | `.goreleaser.yaml` | binaries, archives, deb/rpm/apk (via nfpm), images, Homebrew, Snap | full release of a Go (or Rust, Zig) project in one command | Go-oriented |
| **CPack** (CMake) | `CPACK_*` in `CMakeLists.txt` | DEB, RPM, TGZ, NSIS, DragNDrop, WiX | integrated into the CMake build (`cpack -G DEB`) | packages that poorly comply with distribution policies |
| **cargo-deb**, **cargo-generate-rpm** | `Cargo.toml` (`[package.metadata.deb]`) | deb, rpm | simple for a Rust binary | single binary, minimal dependencies |
| **checkinstall** | intercepted `make install` | deb, rpm, tgz | handy locally | not reproducible; avoid in production |
| **alien** | a package in one format | deb ↔ rpm ↔ tgz conversion | troubleshooting | scripts and dependencies poorly converted |

**nfpm** example (packaging a binary produced by CI):

```yaml
name: myproject
arch: amd64
platform: linux
version: ${VERSION}          # environment variable
release: 1
maintainer: Packaging Team <packaging@example.org>
description: Packaging demonstration tool
license: MIT
depends: [libssl3]
overrides:
  rpm: { depends: [openssl-libs] }
contents:
  - { src: ./build/myproject, dst: /usr/bin/myproject, file_info: { mode: 0755 } }
  - { src: ./packaging/myproject.service, dst: /usr/lib/systemd/system/myproject.service }
  - { src: ./packaging/myproject.conf, dst: /etc/myproject.conf, type: config|noreplace }
scripts:
  postinstall: ./packaging/postinstall.sh
rpm:
  signature: { key_file: ${RPM_KEY} }
deb:
  signature: { key_file: ${DEB_KEY}, method: debsign }
```

```sh
VERSION=1.4.2 nfpm pkg --packager deb --target dist/
VERSION=1.4.2 nfpm pkg --packager rpm --target dist/
fpm -s dir -t deb -n myproject -v 1.4.2 -d libssl3 --prefix / ./usr ./etc
cpack -G "DEB;RPM" --config build/CPackConfig.cmake
```

**When to use them:**

- for **internal** enterprise repositories;
- to distribute a static binary (Go, Rust);
- for agents or tools installed across a heterogeneous fleet.

To get into a distribution, you need a native recipe.

## 10.2 Universal Formats

| Format | Principle | Isolation | Updates | Distribution | Typical use |
|---|---|---|---|---|---|
| **Flatpak** | application + shared *runtime* (freedesktop, GNOME, KDE), OSTree, deduplication | bubblewrap sandbox, XDG portals | OSTree deltas | Flathub, private repositories | desktop applications |
| **Snap** | mounted squashfs image, `snapcraft.yaml`, *bases* (core22, core24) | AppArmor, seccomp, interfaces | automatic, channels (stable, candidate, beta, edge) | Snap Store (Canonical) | desktop, server, IoT (Ubuntu Core) |
| **AppImage** | a self-contained executable file (squashfs + runtime) | none by default | AppImageUpdate (zsync), optional | publisher's website | portable applications |
| **OCI image** | container (Dockerfile, Buildah, ko, Jib) | namespaces, cgroups | new image | registries (Docker Hub, Quay, Harbor) | server services, Kubernetes |
| **systemd sysext** | extension image overlaid on `/usr` (immutable systems) | none | image replacement | signed images (dm-verity) | Flatcar, Fedora CoreOS, immutable systems |

```yaml
# Flatpak manifest (org.example.Myproject.yaml)
app-id: org.example.Myproject
runtime: org.freedesktop.Platform
runtime-version: '24.08'
sdk: org.freedesktop.Sdk
command: myproject
finish-args: [--share=network]
modules:
  - name: myproject
    buildsystem: cmake-ninja
    sources:
      - type: archive
        url: https://example.org/myproject/releases/myproject-1.4.2.tar.gz
        sha256: <checksum>
```

```sh
flatpak-builder --user --install --force-clean build-dir org.example.Myproject.yaml
snapcraft pack; snapcraft upload --release=edge myproject_1.4.2_amd64.snap
appimagetool AppDir/ Myproject-x86_64.AppImage
```

## 10.3 Choosing

![Figure 10.1: Choosing between a native recipe, a multi-format tool, and a universal format.](diagrams/fig-10-1-choosing-a-format.svg)

# 11. Repositories

A repository is a simple file tree served over HTTP(S): the packages and the **indexes** that describe them. The client downloads only the indexes to resolve dependencies, then the selected packages.

## 11.1 RPM Repository (rpm-md)

```text
myrepo/el9/x86_64/
├── Packages/m/myproject-1.4.2-1.el9.x86_64.rpm
└── repodata/
    ├── repomd.xml               root index: list of metadata files + digests + timestamp
    ├── repomd.xml.asc           detached signature (optional, repo_gpgcheck=1)
    ├── <sha256>-primary.xml.zst    names, versions, dependencies, main files
    ├── <sha256>-filelists.xml.zst  complete file list
    ├── <sha256>-other.xml.zst      changelogs
    ├── <sha256>-comps.xml          groups (@development-tools)
    ├── <sha256>-modules.yaml       modularity (RHEL 8/9)
    └── <sha256>-updateinfo.xml.zst update advisories (RHSA, CVE): dnf updateinfo, dnf upgrade --security
```

- **Generation**: `createrepo_c` (with `--update` for incremental runs). `modifyrepo_c` adds `comps`, `updateinfo`, and `modules`.
- **Digests**: file names include their digest, so caches and mirrors never mix two versions.
- **Client**: `.repo` in `/etc/yum.repos.d/`, with `baseurl` or `metalink`/`mirrorlist`, `gpgcheck=1`, `gpgkey=`, `repo_gpgcheck`. The `metalink` also provides the expected digest of `repomd.xml`, which protects against a stale or malicious mirror.

```ini
# /etc/yum.repos.d/myrepo.repo
[myrepo]
name=My internal repository - EL$releasever
baseurl=https://packages.example.org/el$releasever/$basearch/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.example.org/RPM-GPG-KEY-example
```

## 11.2 APT Repository

```text
myrepo/
├── dists/bookworm/
│   ├── Release             suite, codename, components, architectures, Date, Valid-Until,
│   │                       SHA256 of each index below
│   ├── Release.gpg         detached signature of Release (legacy scheme)
│   ├── InRelease           clear-signed Release (current scheme, a single request)
│   └── main/
│       ├── binary-amd64/Packages.xz    one paragraph per .deb: Package, Version, Depends,
│       │                               Filename, Size, SHA256
│       ├── binary-arm64/Packages.xz
│       ├── source/Sources.xz
│       └── i18n/Translation-en.xz
└── pool/main/m/myproject/
    ├── myproject_1.4.2-1_amd64.deb
    └── myproject_1.4.2-1.dsc, .orig.tar.gz, .debian.tar.xz
```

- **`pool/`** contains every file exactly once. The `dists/` entries point to it per suite (bookworm, trixie, stable).
- **by-hash**: `Acquire-By-Hash` allows downloading `Packages` by digest (`by-hash/SHA256/...`), which avoids *Hash Sum mismatch* errors during a mirror update.
- **Client**: *deb822* format (`/etc/apt/sources.list.d/*.sources`), with `Signed-By`, which **restricts the key to this repository**. The old global `apt-key` keyring is deprecated and must no longer be used.

```ini
# /etc/apt/sources.list.d/myrepo.sources
Types: deb
URIs: https://packages.example.org/debian
Suites: bookworm
Components: main
Architectures: amd64 arm64
Signed-By: /etc/apt/keyrings/example.asc
```

## 11.3 Repository Management Tools

| Tool | Formats | Functions | Use |
|---|---|---|---|
| **createrepo_c** | RPM | generates `repodata` | foundation of every RPM repository |
| **reprepro** | DEB | adds `.changes`/`.deb`, manages suites and components, signs Release | simple APT repository on a web server |
| **aptly** | DEB | mirrors, local repositories, immutable **snapshots**, merging, publishing (S3, Swift, files) | promotion by snapshots, frozen environments |
| **dak**, **mini-dak** | DEB | Debian-style archive management | very large archives |
| **Pulp 3** | RPM, DEB, Python, OCI, files... | synchronization, repository versions, publications, distributions, filters, signing | foundation of Red Hat Satellite, Foreman/Katello, Uyuni |
| **Satellite**, **Foreman/Katello**, **Uyuni/SUSE Manager** | RPM, DEB | *content views* and *lifecycle environments* (Library → Dev → Prod), batch patching | enterprise RHEL and SUSE fleets |
| **JFrog Artifactory**, **Sonatype Nexus**, **Cloudsmith**, **packagecloud** | RPM, DEB, and many others | hosted, proxy, and virtual (aggregate) repositories, permissions, retention | multi-language enterprise repository |
| **Gitea/Forgejo**, **GitLab** (package registry) | DEB, RPM, Alpine, Arch (Forgejo) | repository built into the forge | small teams |
| **repo-add**, **apk index** | pacman, apk | `.db.tar.zst` database, signed `APKINDEX.tar.gz` | Arch and Alpine repositories |

## 11.4 Client-Side Resolution Algorithm

**dnf, zypper, and libsolv.** dnf (via libdnf) and zypper rely on **libsolv**:

1. The indexes are loaded into a *pool*.
2. The request (install X, upgrade everything) is translated into a **SAT problem**: each package is a Boolean variable, each dependency a clause.
3. The solver looks for an assignment that satisfies all the clauses, minimizing changes and preferring recent versions, the same architecture, and the same *vendor*.
4. On failure, it proposes solutions (remove, downgrade).

**APT** uses its own solver, historically heuristic and greedy, in two steps:

1. Mark the packages to install and their dependencies, according to the **pinning priorities** (*pinning*: 500 by default, 990 for the target release, 100 for backports, 1001 to force a downgrade).
2. Fix the breakages.

APT 3.0 (Debian 13) includes a new solver. External solvers can be used through the EDSP protocol (`apt -s --solver aspcud`).

![Figure 11.1: Client-side resolution sequence, from the install request to the updated package database.](diagrams/fig-11-1-client-resolution-sequence.svg)

```sh
createrepo_c --update --compress-type=zstd myrepo/el9/x86_64/
modifyrepo_c --mdtype=updateinfo updateinfo.xml myrepo/el9/x86_64/repodata/
reprepro -b /srv/apt includedeb bookworm dist/myproject_1.4.2-1_amd64.deb
reprepro -b /srv/apt include bookworm myproject_1.4.2-1_amd64.changes
aptly repo create internal && aptly repo add internal dist/*.deb
aptly snapshot create internal-2026-12-03 from repo internal
aptly publish snapshot -distribution=bookworm internal-2026-12-03 s3:packages:
dnf repoquery --whatrequires libmyproject; dnf repoquery --requires --resolve myproject
apt-cache policy myproject; apt-cache rdepends myproject
```

# 12. Signing and Chain of Trust

The two major families protect integrity differently:

- **RPM signs each package**, and optionally the repository metadata. An RPM downloaded on its own remains verifiable.
- **APT signs the repository metadata**, which contains the package digests. A standalone `.deb` cannot be verified without its repository.

In both cases, the root of trust is an **OpenPGP public key installed on the client**: through the distribution's `*-release` or `*-keyring` package, or by the administrator.

| Step | RPM (Fedora, RHEL, SUSE) | APT (Debian, Ubuntu) | pacman | apk |
|---|---|---|---|---|
| What is signed | each package (header); `repomd.xml` (optional) | `InRelease`/`Release.gpg`; `.dsc` and `.changes` on upload | each package (`.sig`) and the database | each package and `APKINDEX` |
| Signing tool | `rpmsign --addsign` (`rpm --addsign`), `sigul`, `obs-signd` | `gpg --clearsign` via reprepro, aptly, dak; `debsign` for uploads | `makepkg --sign`, `repo-add -s` | `abuild-sign` |
| Client-side keys | `/etc/pki/rpm-gpg/`, `rpm --import`, `gpgkey=` | `/usr/share/keyrings/*.gpg`, `/etc/apt/keyrings/`, `Signed-By` | `archlinux-keyring`, `pacman-key` | `/etc/apk/keys/` |
| Verification | `gpgcheck=1` (package), `repo_gpgcheck=1` (repository), `rpm -K` | automatic (refused if unsigned, unless `[trusted=yes]`) | `SigLevel = Required` | automatic |
| Library | rpm-sequoia (Fedora 38+, RHEL 10) or GnuPG depending on the build | gpgv or sqv (Sequoia, APT 3) | GPGME | OpenSSL (RSA) |

## 12.1 Signing in Practice

```sh
# Dedicated signing key (ideally generated and kept offline or in an HSM)
gpg --quick-gen-key 'Example Packages <packaging@example.org>' rsa4096 sign 3y
gpg --armor --export packaging@example.org > RPM-GPG-KEY-example

# RPM
echo '%_gpg_name packaging@example.org' >> ~/.rpmmacros
rpmsign --addsign dist/*.rpm                 # or --resign
rpm --import RPM-GPG-KEY-example && rpm -Kv dist/myproject-1.4.2-1.el9.x86_64.rpm
gpg --detach-sign --armor myrepo/el9/x86_64/repodata/repomd.xml

# APT (reprepro signs automatically with SignWith: in conf/distributions)
gpg --clearsign -o InRelease Release; gpg -abs -o Release.gpg Release
debsign -k packaging@example.org myproject_1.4.2-1_source.changes
gpg --export packaging@example.org > /etc/apt/keyrings/example.gpg                 # client side
```

## 12.2 Signing at Scale

The private signing key of a distribution or a company must **never** reside on a builder. A dedicated **signing service** is used instead:

- **sigul** (Fedora, CentOS): client → *bridge* → server architecture. The server accepts no incoming connections and holds the keys (encrypted, or in an HSM). Robosignatory automates signing of tagged builds.
- **obs-signd** (OBS): `signd` daemon called by `bs_signer`, one key per project (`osc signkey`), HSM possible.
- **Debian**: the buildds sign their uploads. The archive is signed with the `ftp-master` keys (one key per stable release, plus an automatic archive key). The keys are distributed by `debian-archive-keyring`.
- **Enterprise**:
  - GPG with the key on a smart card or an HSM (`gpg-agent` + `scdaemon`, or PKCS#11 via `gnupg-pkcs11-scd`);
  - Vault with a signing plugin;
  - cloud KMS service (AWS KMS, GCP KMS) with an OpenPGP bridge;
  - signing in a dedicated, protected CI job (environment with approval).

![Figure 12.1: Signing at scale through a dedicated signing service; the private key never leaves the HSM.](diagrams/fig-12-1-signing-service-sequence.svg)

## 12.3 Key Lifecycle

- **One key per major release** (RHEL 9, Debian 12) or per product. This limits the impact of a compromise and allows clean expiration.
- **Algorithms**: RSA 4096 or Ed25519. RPM and APT now reject SHA-1 for signatures (Fedora, RHEL 9, Debian since 2024). Post-quantum signatures (ML-DSA) are arriving with RPM 6 and OpenPGP v6: check that your toolchain supports them.
- **Rotation**:
  1. publish the new key in the `*-keyring` package **before** using it;
  2. sign with both keys during a transition;
  3. retire the old one.
- **Expiration**: an expiration date forces rotation. Remember to extend it before the deadline; otherwise, every client rejects the repository.
- **Revocation**: a revocation certificate generated at creation time and kept offline, plus a documented procedure for publishing a new keyring.
- **Beyond OpenPGP**: signing of kernel modules and of the boot chain (X.509, Secure Boot) is covered in the *DKMS* and *Linux Boot* documents. Sigstore (cosign, signatures without long-lived keys, Rekor transparency log) is used mainly for OCI images and release artifacts (section 13).

# 13. Professional CI/CD and Supply Chain

In companies, distribution build systems (Koji, OBS, Launchpad) are often replaced or complemented by the **forge's CI**: GitLab CI, GitHub Actions, Jenkins, Tekton, Buildkite. The principles remain the same:

- isolated build per target;
- installation tests;
- signing separated from the build;
- publication to a versioned repository;
- controlled promotion.

## 13.1 Reference Pipeline

![Figure 13.1: Reference pipeline, from a signed tag to the production repository.](diagrams/fig-13-1-reference-pipeline.svg)

**Core principle: promote the same binaries; do not rebuild.** In practice:

- with aptly, you publish a *snapshot* to another publishing endpoint;
- with Pulp or Satellite, you promote a *content view*;
- with Artifactory, you copy to another repository.

## 13.2 Multi-Distribution GitLab CI Example

```yaml
stages: [build, test, sign, publish]

.deb_build: &deb_build
  stage: build
  script:
    - apt-get update && apt-get install -y build-essential devscripts equivs
    - mk-build-deps -i -r -t 'apt-get -y --no-install-recommends' debian/control
    - dpkg-buildpackage -us -uc -b
    - mkdir -p dist/$CI_JOB_NAME && mv ../*.deb ../*.buildinfo ../*.changes dist/$CI_JOB_NAME/
    - lintian --fail-on error dist/$CI_JOB_NAME/*.changes
  artifacts: { paths: [dist/] }

deb:debian12: { <<: *deb_build, image: debian:bookworm }
deb:ubuntu2404: { <<: *deb_build, image: ubuntu:24.04 }

.rpm_build: &rpm_build
  stage: build
  script:
    - dnf -y install rpm-build rpmdevtools rpmlint 'dnf-command(builddep)'
    - rpmdev-setuptree && spectool -g -C ~/rpmbuild/SOURCES myproject.spec
    - dnf -y builddep myproject.spec
    - rpmbuild -ba myproject.spec
    - mkdir -p dist/$CI_JOB_NAME && cp ~/rpmbuild/RPMS/*/*.rpm ~/rpmbuild/SRPMS/*.rpm dist/$CI_JOB_NAME/
    - rpmlint dist/$CI_JOB_NAME/*.rpm
  artifacts: { paths: [dist/] }

rpm:el9: { <<: *rpm_build, image: rockylinux/rockylinux:9 }
rpm:fedora41: { <<: *rpm_build, image: fedora:41 }

install-test:el9:
  stage: test
  image: rockylinux/rockylinux:9
  needs: [rpm:el9]
  script:
    - dnf -y install dist/rpm:el9/myproject-[0-9]*.x86_64.rpm dist/rpm:el9/myproject-libs-*.x86_64.rpm
    - myproject --version
    - dnf -y remove myproject

sbom:
  stage: test
  image: anchore/syft:latest
  script: [syft dir:dist -o spdx-json=dist/sbom.spdx.json]
  artifacts: { paths: [dist/sbom.spdx.json] }

sign:
  stage: sign
  environment: signing          # protected environment, approval required
  rules: [{ if: $CI_COMMIT_TAG }]
  script:
    - ./ci/sign.sh dist/          # rpmsign + gpg via HSM or KMS
  artifacts: { paths: [dist/] }

publish:dev:
  stage: publish
  rules: [{ if: $CI_COMMIT_TAG }]
  script:
    - ./ci/publish.sh dev dist/ # createrepo_c, aptly snapshot + publish
```

In production, rpmbuild in an image is often replaced by **mock** (chroot of the exact target), and dpkg-buildpackage by **sbuild**. You can also delegate the build to **OBS** or **Copr** from the CI. This then requires privileged runners, or dedicated images with user namespaces.

**GitHub Actions**: same structure, with a `strategy.matrix` over the images. Provenance attestations are native (`actions/attest-build-provenance`). Use `ubuntu-24.04-arm` runners for arm64, or `docker/setup-qemu-action` for emulation.

## 13.3 Software Supply Chain

| Requirement | What is produced | Tools |
|---|---|---|
| **Inventory (SBOM)** | list of the components and versions of each package, in SPDX or CycloneDX format | Syft, Trivy, `cdxgen`, Yocto `create-spdx`, Fedora/RHEL SBOMs published by Red Hat |
| **Vulnerabilities** | SBOM ↔ CVE mapping, advisories (`updateinfo`, DSA/USN, OVAL, CSAF/VEX) | Grype, Trivy, OpenSCAP, Vulnerability Exploitability eXchange |
| **Provenance** | signed attestation: which source, which builder, which steps (SLSA, in-toto) | SLSA GitHub generator, GitLab provenance, Tekton Chains, Witness |
| **Build integrity** | isolated, ephemeral builder; versioned build definitions; no undeclared network access | mock, sbuild, OBS, disposable runners |
| **Verifiability** | reproducible builds, independent rebuilds | reprotest, diffoscope, rebuilderd |
| **Signing** | signed packages and repositories, protected keys | rpmsign, sigul, HSM, Sigstore/cosign for ancillary artifacts |
| **Upstream sources** | verification of upstream signatures, digest pinning, audited vendoring | `%gpgverify`, `uscan` + `signing-key.asc`, `validpgpkeys` |

**SLSA levels** (*Supply-chain Levels for Software Artifacts*, v1.0, Build track):

- **Build L1**: provenance exists.
- **Build L2**: provenance is signed by a hosted build platform.
- **Build L3**: the platform is hardened. Builds are isolated from one another, and signing secrets are inaccessible to the build code.

Distribution systems (Koji, OBS, buildd) already meet a good share of these requirements, without always publishing provenance in SLSA format.

**Regulation**: the European *Cyber Resilience Act* (phased in through December 2027) requires, among other things, vulnerability management and the ability to provide an SBOM for digital products placed on the market. This is a strong reason to industrialize these steps. Check the exact obligations and their dates for your case.

```sh
syft packages file:dist/myproject_1.4.2-1_amd64.deb -o cyclonedx-json
trivy fs --scanners vuln dist/
grype sbom:dist/sbom.spdx.json
cosign sign-blob --bundle myproject.bundle dist/myproject-1.4.2.tar.gz                     # release artifact
gh attestation verify dist/myproject_1.4.2-1_amd64.deb --owner example
```

# 14. Workflow Comparison and Tool Choice

## 14.1 Official Workflows Side by Side

| Step | Debian | Ubuntu | Fedora | RHEL / CentOS Stream | openSUSE / SLE | Arch | Alpine |
|---|---|---|---|---|---|---|---|
| Recipe | `debian/` | `debian/` | `.spec` | `.spec` | `.spec` + `.changes` | `PKGBUILD` | `APKBUILD` |
| Recipe repository | Salsa (gbp, DEP-14) | Launchpad (git-ubuntu) | dist-git (fedpkg) | CentOS Stream GitLab (centpkg) | OBS (osc) | Arch GitLab (pkgctl) | GitLab aports |
| Clean local build | sbuild, pbuilder | sbuild (`mk-sbuild`) | mock | mock | `osc build` | `pkgctl build` | `abuild -r` |
| Official build | buildd (wanna-build) | Launchpad | Koji | CentOS Koji, Brew (RHEL) | OBS | builders + `pkgctl release` | Alpine builders |
| New package review | NEW queue (ftp-master) | archive admins (NEW) | Bugzilla review | internal Red Hat process | SR review, *legal review* | trusted users or official package | merge request review |
| Automated tests | autopkgtest (debci), piuparts | autopkgtest | Fedora CI, tmt, rpminspect | gating (tmt, rpminspect, OSCI) | openQA, staging | (manual, signoffs) | GitLab CI |
| Promotion to stable | britney2 (unstable → testing) | proposed-migration, SRU | Bodhi (testing → stable) | errata, composes | staging → Tumbleweed snapshot; maintenance for Leap/SLE | `-testing` → stable | `edge` → stable branches |
| Signing | buildd + archive (ftp-master) | Launchpad (archive key, per-PPA key) | sigul (Robosignatory) | Red Hat infrastructure | obs-signd | packager's key | builder's key |
| Personal repository | (not official) | PPA | Copr | Copr (EPEL) | `home:` in OBS | AUR (recipes only) | (none) |

## 14.2 Decision Tree for a Team

![Figure 14.1: Decision tree for a team choosing its packaging toolchain.](diagrams/fig-14-1-team-decision-tree.svg)

## 14.3 Recommendations by Context

| Context | Recommendation |
|---|---|
| Contributing to a distribution | follow its tools and policy exactly (sections 5, 7, 9); go through a sponsor or a review |
| Software vendor shipping for several distributions | OBS, or matrix CI with mock and sbuild; signed repositories per distribution; key in an HSM |
| Internal tools in Go or Rust | nfpm or GoReleaser, Artifactory or Nexus repository, promotion between repositories |
| Enterprise RHEL fleet | Satellite or Foreman/Katello: content views, environments, internal repositories added as *custom products* |
| Debian/Ubuntu fleet | aptly (snapshots per environment) or Landscape; `Signed-By` per repository |
| Embedded | Yocto (packages + image + SBOM) or Buildroot (image only) |
| Desktop application | Flatpak on Flathub, plus native packages if the distributions accept them |
| Strong need for reproducibility and rollback | Nix or Guix, or immutable images (OSTree, bootc) |

# 15. Best Practices and Troubleshooting

## 15.1 Best Practices

**Recipe**

- **Upstream source**: start from a verified upstream tarball or tag, never from a modified local copy.
- **Patches**: one patch per topic, documented (DEP-3, or a comment in the spec), and sent upstream.
- **Build dependencies**: all declared, and verified by a build in a minimal chroot.
- **Libraries**: no undeclared bundled copies. Use the distribution's libraries.
- **Package contents**:
  - split `-libs`/`libX`, `-devel`/`-dev`, and `-doc`;
  - do not ship `.la` files or static libraries without a reason;
  - install licenses with `%license` or in `copyright`.
- **System integration**: use declarative mechanisms rather than scripts:
  - `sysusers.d` for users;
  - `tmpfiles.d` for directories;
  - the systemd macros for services;
  - triggers for caches.
- **Configuration files**: `%config(noreplace)` or conffiles. Do not modify another package's configuration: use a file in `*.d/`.

**Versions**

- **Pre-releases**: `~` for pre-releases, `^` (RPM) or `+git<date>` for snapshots.
- **Epoch**: only as a last resort, because it is permanent.
- **Release number**: increment it on every packaging change, and reset it to 1 on every new upstream version.
- **Rebuild for an older series**: use a suffix that sorts **before** the version of the next series. Examples: `~bpo12+1`, `~ubuntu22.04.1`, or a dist tag `.el9`/`.el10`. This way, the distribution upgrade correctly replaces the package.

**Industrialization**

- **Isolation**: always build in a clean chroot or container, without network access, under an unprivileged account.
- **Automated checks**: lint; installation tests, upgrade tests from the previous version, and removal tests.
- **Keys**: signing separated from the build; keys in an HSM, with documented rotation.
- **Repositories**: immutable repositories (snapshots), promotion without rebuild, and retention of old versions for rollbacks.
- **Traceability**: `.buildinfo`, build logs, SBOM, and provenance archived with each version.

## 15.2 Common Build Errors

| Message | Cause | Remedy |
|---|---|---|
| *Installed (but unpackaged) file(s) found* (RPM) | installed file not listed in `%files` | add it to the right subpackage, or delete it in `%install` if it is not needed |
| *dh_missing: … exists in debian/tmp but is not installed to anywhere* | file missing from the `*.install` files | complete `debian/*.install` or `debian/not-installed` |
| *File not found: /builddir/build/BUILDROOT/...* | wrong `%files` path (lib vs. lib64, compressed man page name) | use the macros (`%{_libdir}`) and patterns (`.1*`) |
| *error: Failed build dependencies* / *Unmet build dependencies* | `BuildRequires`/`Build-Depends` missing, or absent from the target's repository | `dnf builddep`, `mk-build-deps`; enable the repository (EPEL, CRB, backports) |
| failure only in a clean chroot | undeclared build dependency, used from the host system | reproduce with `mock --shell` or sbuild and declare the dependency |
| network failure during the build | download (pip, npm, go, cargo) in the middle of the build | vendor, or package the dependencies; OBS services (`go_modules`, `cargo_vendor`) |
| *dpkg-gensymbols: … some symbols or patterns disappeared* | ABI break, or private symbol exported by mistake | check the ABI (abi-compliance-checker, libabigail); change the soname if the break is real |
| *Hash Sum mismatch* (apt side) | mirror being updated, or caching proxy | `Acquire-By-Hash`, purge the proxy, `apt clean` |
| *Header V4 RSA/SHA256 Signature, key ID …: NOKEY* | public key not imported | `rpm --import`, `gpgkey=` in the `.repo` |
| *NO_PUBKEY* / *The following signatures couldn't be verified* | key missing or not associated with the repository | install the key and reference it with `Signed-By` |
| *conflicts with file from package* | two packages ship the same file | move the file, or `Conflicts`/`Replaces` + `Breaks`/`Obsoletes` when renaming |

## 15.3 Common Installation Errors

| Problem | Cause | Remedy |
|---|---|---|
| scriptlet failure, package half-installed | script not idempotent, or dependent on a particular state | make the scripts tolerant (ancillary commands followed by `|| :`), test upgrade and removal |
| service restarted at the wrong time, or not restarted | systemd macros missing or misplaced | `%systemd_postun_with_restart`, `dh_installsystemd --restart-after-upgrade` |
| version never upgraded | version considered older (`1.0.a`, epoch, dist tag) | check with `rpmdev-vercmp` or `dpkg --compare-versions` |
| dependency that cannot be satisfied on the target | build done against a newer library (host or wrong chroot) | build in the chroot of the exact target (`mock -r rhel-9`, `sbuild -d bookworm`) |
| 32-bit package pulled in for a dependency | `Requires` without `%{?_isa}` | add `%{?_isa}`; on the DEB side, correct `Multi-Arch` |
| `.rpmnew`/`.dpkg-dist` files left everywhere | configuration modified both by the administrator and by the package | `*.d/` files for overrides, `rpmconf -a`, `ucf` |

```sh
rpm -qp --scripts x.rpm; rpm -q --triggers myproject
sudo dnf history info last; sudo dnf history undo last
rpm -Va myproject                       # files modified since installation
dpkg --audit; sudo dpkg --configure -a; sudo apt -f install
sudo sh -x /var/lib/dpkg/info/myproject.postinst configure 1.4.1   # debug a script
sudo DEBIAN_FRONTEND=noninteractive apt-get -o Dpkg::Options::=--force-confold install myproject
find /etc -name '*.rpmnew' -o -name '*.dpkg-dist'
```

# 16. Glossary

| Term | Definition |
|---|---|
| **ABI** | binary interface of a library; breaking it requires a soname change and a transition |
| **apk** | Alpine's package manager and package format |
| **AUR** | *Arch User Repository*: community PKGBUILD recipes, without binaries |
| **autopkgtest** | Debian/Ubuntu integration tests run against the installed package (DEP-8) |
| **BitBake** | Yocto/OpenEmbedded task engine that runs `.bb` recipes |
| **Bodhi** | Fedora's update manager (testing → stable) |
| **britney2** | tool that decides the migration of packages from unstable to testing (Debian) or from -proposed to the release (Ubuntu) |
| **build-id** | unique identifier of an ELF binary, used to locate its debug symbols |
| **buildd** | Debian's automatic build machine |
| **.buildinfo** | file that describes the exact environment of a Debian build, for reproducibility |
| **.changes** | signed file that describes a Debian upload (files, digests, changelog) |
| **chroot** | isolated root in which a package is built with only its dependencies |
| **conffile** | configuration file managed by dpkg, preserved when locally modified |
| **Copr** | Fedora service for personal repositories built with mock |
| **dak** | *Debian Archive Kit*: software that manages the Debian archive |
| **debhelper (dh)** | set of `dh_*` commands that automate building a `.deb` |
| **debuginfo / dbgsym** | separate packages containing the debug symbols |
| **DEP-3, DEP-5, DEP-8, DEP-14** | Debian conventions: patch headers, machine-readable copyright, autopkgtest tests, Git layout |
| **DESTDIR / buildroot** | temporary root into which files are installed before being archived |
| **dist tag** | release suffix that identifies the distribution (`.fc41`, `.el9`) |
| **dist-git** | Git repository containing the spec, patches, and references to the sources (Fedora, CentOS) |
| **.dsc** | signed descriptor of a Debian source package |
| **EPEL** | *Extra Packages for Enterprise Linux*: Fedora packages for RHEL and derivatives |
| **epoch** | overriding version prefix, used when the version scheme goes backward |
| **EVR, NEVRA** | epoch-version-release; name-epoch-version-release-architecture (RPM) |
| **fakeroot** | simulates root privileges to create archives with the correct ownership (unnecessary with `Rules-Requires-Root: no`) |
| **gating** | automatic blocking of an update until tests have passed |
| **gbp** | git-buildpackage |
| **HSM** | hardware security module that stores the signing keys |
| **Koji** | Fedora and CentOS build system (Brew at Red Hat) |
| **Launchpad** | Ubuntu's platform: archive, PPAs, builds, bugs |
| **libsolv** | SAT-based dependency resolution library (dnf, zypper) |
| **lintian, rpmlint, namcap** | compliance checkers for DEB, RPM, and Arch packages |
| **lookaside cache** | storage for source tarballs referenced by digest in dist-git |
| **mock** | RPM build tool using a clean chroot |
| **multiarch** | simultaneous installation of libraries for several architectures (Debian) |
| **NEW queue** | review queue for new Debian and Ubuntu packages |
| **nfpm, fpm** | multi-format package generators |
| **OBS** | Open Build Service: multi-distribution, multi-architecture builds, signed repositories |
| **osc** | OBS command-line client |
| **PKGBUILD, APKBUILD** | Arch and Alpine build recipes |
| **PPA** | *Personal Package Archive* on Launchpad |
| **pristine-tar** | tool that recreates a bit-for-bit identical upstream tarball from Git |
| **prjconf** | configuration of an OBS project (macros, dependency preferences) |
| **Provenance** | signed attestation of how an artifact was built (SLSA, in-toto) |
| **Release / InRelease** | signed root index of an APT suite |
| **repomd.xml** | root index of an RPM repository |
| **Reproducible (build)** | build that yields a bit-for-bit identical result from the same inputs |
| **rich dependencies** | RPM Boolean dependencies (`and`, `or`, `if`, `with`) |
| **SBOM** | *Software Bill of Materials*: inventory of components (SPDX, CycloneDX) |
| **sbuild** | Debian build tool using a clean chroot |
| **scriptlet / maintainer script** | script run on installation, upgrade, or removal |
| **side tag** | temporary Koji tag for rebuilding several related packages |
| **sigul, obs-signd** | signing services of Fedora and OBS |
| **SLSA** | framework of security levels for the software supply chain |
| **soname** | name of a shared library, including its ABI version (`libfoo.so.1`) |
| **SRPM** | RPM source package (`.src.rpm`): spec + sources + patches |
| **SRU** | *Stable Release Update*: update process for a released Ubuntu version |
| **submit request (SR)** | request to integrate a package from one OBS project into another |
| **symbols file** | list of a library's symbols with the minimum version that provides each one (Debian) |
| **transition** | coordinated rebuild of all packages that depend on a library whose ABI changes |
| **trigger** | mechanism that runs a script when another package or a path changes |
| **Upstream** | original project of the software; **downstream**: the distribution that packages it |
| **vendoring** | inclusion of a language's dependencies in the sources, to build without network access |

# 17. Index

| Entry | Sections |
|---|---|
| abuild, APKBUILD | 2.3, 9.2, 14.1 |
| alien | 10.1 |
| AppImage | 10.2 |
| apt, APT (repositories, solver, pinning) | 11.2, 11.4, 12 |
| aptly | 11.3, 13.1 |
| Artifactory, Nexus | 11.3, 13.1 |
| AUR | 9.1, 14.1 |
| autopkgtest, debci | 7.1, 7.4, 7.5 |
| Autotools, CMake, Meson | 3.2 |
| BitBake, Yocto | 9.6 |
| Bodhi | 5.1, 5.3 |
| britney2, proposed-migration | 7.4, 7.5 |
| Buildroot | 9.6 |
| Cargo, Go, Python, npm, Maven | 3.2 |
| CentOS Stream, RHEL, Rocky, Alma | 5.5 |
| checkinstall | 10.1 |
| conffiles, `%config(noreplace)` | 4.7, 6.6 |
| Copr | 5.1, 5.3 |
| CPack | 10.1 |
| createrepo_c, modifyrepo_c | 11.1 |
| Cyber Resilience Act | 13.3 |
| dak, ftp-master, NEW queue | 7.1, 7.4 |
| debhelper, dh | 6.3 |
| `debian/control`, `rules`, `changelog` | 6.1 |
| debsign, dput | 6.6, 7.4, 12.1 |
| debuginfo, dbgsym | 3.3, 4.5 |
| Dependencies (types) | 2.4 |
| dist-git, fedpkg | 5.1, 5.3 |
| dpkg, dpkg-deb, DEB format | 2.2, 6.6 |
| dpkg-buildpackage, debuild | 6.2 |
| dpkg-shlibdeps, symbols | 6.5 |
| ebuild, emerge | 9.3 |
| fakeroot, Rules-Requires-Root | 6.2 |
| fedora-review | 5.1, 5.3 |
| Flatpak | 10.2 |
| fpm, nfpm | 10.1 |
| git-buildpackage (gbp), pristine-tar | 7.2 |
| git-ubuntu | 7.5 |
| GitHub Actions | 13.2 |
| GitLab CI | 13.2 |
| GoReleaser | 10.1 |
| HSM | 12.2 |
| Koji | 5.1, 5.3 |
| Launchpad, PPA | 7.5 |
| libsolv, dnf, zypper | 11.4 |
| lintian | 6.6, 7.1 |
| Maintainer scripts, dpkg triggers | 6.6 |
| makepkg, PKGBUILD, pkgctl | 2.3, 9.1 |
| mock | 5.2 |
| multiarch | 6.1, 6.2 |
| Nix, Guix | 9.4 |
| OBS, osc, `_service`, prjconf | 8 |
| OBS Light, GBS | 8.6 |
| openQA | 5.6, 8.4 |
| Packit | 5.4 |
| pbuilder, cowbuilder | 7.1, 7.3 |
| piuparts | 7.1 |
| Pulp, Satellite, Foreman/Katello, Uyuni | 11.3 |
| reprepro | 11.3, 12.1 |
| Reproducible builds | 3.4, 13.3 |
| rpm, RPM format | 2.1 |
| RPM scriptlets, triggers | 4.6 |
| rpmbuild (phases) | 4.4 |
| rpmdevtools, spectool | 4.7, 5.1 |
| rpmlint | 5.1 |
| rpmsign | 12.1 |
| SBOM, Syft, Trivy, Grype | 13.3 |
| sbuild, mmdebstrap | 7.3 |
| sigul, obs-signd | 12.2 |
| SLSA, provenance | 13.3 |
| Snap | 10.2 |
| `.spec` (complete example) | 4.2 |
| SRU | 7.5 |
| Version comparison | 2.5, 15.3 |
| Void, Slackware, Mageia, Solus | 9.5 |

# 18. Reference Links

**RPM and the Red Hat / Fedora Ecosystem**

- RPM: <https://rpm.org> and <https://rpm-software-management.github.io/rpm/manual/> (spec, macros, dependencies, triggers, declarative build)
- RPM Packaging Guide: <https://rpm-packaging-guide.github.io>
- Fedora Packaging Guidelines: <https://docs.fedoraproject.org/en-US/packaging-guidelines/>
- Fedora Package Maintainer docs (fedpkg, Koji, Bodhi): <https://docs.fedoraproject.org/en-US/package-maintainers/>
- mock: <https://rpm-software-management.github.io/mock/>
- Koji: <https://docs.pagure.org/koji/>
- Copr: <https://docs.pagure.org/copr.copr/>
- Packit: <https://packit.dev/docs>
- CentOS Stream contributors: <https://docs.centos.org/en-US/stream-contrib/>
- createrepo_c: <https://github.com/rpm-software-management/createrepo_c>
- libsolv: <https://github.com/openSUSE/libsolv>

**Debian and Ubuntu**

- Debian Policy Manual: <https://www.debian.org/doc/debian-policy/>
- Guide for Debian Maintainers: <https://www.debian.org/doc/manuals/debmake-doc/>
- Debian Developer's Reference: <https://www.debian.org/doc/manuals/developers-reference/>
- debhelper: <https://manpages.debian.org/debhelper> and <https://manpages.debian.org/dh>
- DEP (Debian Enhancement Proposals): <https://dep-team.pages.debian.net>
- git-buildpackage: <https://honk.sigxcpu.org/projects/git-buildpackage/manual-html/>
- sbuild: <https://wiki.debian.org/sbuild>
- Lintian: <https://lintian.debian.org> (tags) and <https://udd.debian.org/lintian/>
- britney and migration to testing: <https://release.debian.org/doc/britney/> and <https://www.debian.org/devel/testing>
- Salsa CI: <https://salsa.debian.org/salsa-ci-team/pipeline>
- Ubuntu Packaging Guide: <https://canonical-ubuntu-packaging-guide.readthedocs-hosted.com>
- Launchpad PPA: <https://help.launchpad.net/Packaging/PPA>
- Ubuntu SRU: <https://documentation.ubuntu.com/sru/>
- SecureApt and repository format: <https://wiki.debian.org/SecureApt> and <https://wiki.debian.org/DebianRepository/Format>

**OBS and SUSE**

- Open Build Service User Guide: <https://openbuildservice.org/help/manuals/obs-user-guide/>
- OBS Admin Guide: <https://openbuildservice.org/help/manuals/obs-admin-guide/>
- osc: <https://github.com/openSUSE/osc>
- openSUSE Packaging Guidelines: <https://en.opensuse.org/openSUSE:Packaging_guidelines>
- openQA: <https://open.qa>

**Other Distributions and Tools**

- Arch: <https://wiki.archlinux.org/title/PKGBUILD>, <https://wiki.archlinux.org/title/Makepkg>, <https://wiki.archlinux.org/title/DeveloperWiki:Building_in_a_clean_chroot>
- Alpine: <https://wiki.alpinelinux.org/wiki/Creating_an_Alpine_package>
- Gentoo Development Guide: <https://devmanual.gentoo.org>
- Nixpkgs manual: <https://nixos.org/manual/nixpkgs/stable/>
- Guix manual (packaging): <https://guix.gnu.org/manual/en/html_node/Defining-Packages.html>
- Yocto Project: <https://docs.yoctoproject.org>
- Buildroot: <https://buildroot.org/docs.html>
- nfpm: <https://nfpm.goreleaser.com>; fpm: <https://fpm.readthedocs.io>; GoReleaser: <https://goreleaser.com>
- Flatpak: <https://docs.flatpak.org>; Snapcraft: <https://snapcraft.io/docs>; AppImage: <https://docs.appimage.org>
- aptly: <https://www.aptly.info>; reprepro: <https://salsa.debian.org/debian/reprepro>; Pulp: <https://pulpproject.org>

**Supply Chain and Reproducibility**

- Reproducible Builds: <https://reproducible-builds.org> (including `SOURCE_DATE_EPOCH`)
- SLSA: <https://slsa.dev>
- in-toto: <https://in-toto.io>; Sigstore: <https://www.sigstore.dev>
- SPDX: <https://spdx.dev>; CycloneDX: <https://cyclonedx.org>
- Syft and Grype: <https://github.com/anchore>; Trivy: <https://trivy.dev>
- Filesystem Hierarchy Standard: <https://refspecs.linuxfoundation.org/fhs.shtml>
- UAPI Group (sysusers, systemd specifications): <https://uapi-group.org/specifications/>

Some details come from memory and may have changed. Check them against the documentation above before applying them in production, in particular:

- tool versions (RPM 6, APT 3, apk v3);
- forge migrations (Fedora to Forgejo);
- the history of OBS Light;
- the exact URLs.
