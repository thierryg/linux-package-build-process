# Building Linux Packages

A technical guide to building Linux packages — RPM, DEB, and others — from
source code to a signed, published repository.

It covers package anatomy, the source-to-binary build, RPM and DEB in detail
(spec files, `debian/` directory, macros, scriptlets, dependencies), the
Red Hat/Fedora/SUSE and Debian/Ubuntu ecosystems and their build tools,
Open Build Service (OBS), other distributions, multi-format tools and
universal formats, repository management, signing and the chain of trust,
professional CI/CD and supply-chain security, a workflow comparison,
best practices, and troubleshooting.

## Documents

| File | Description |
| :--- | :--- |
| [docs/linux-packages-rpm-deb-source-to-repository.pdf](docs/linux-packages-rpm-deb-source-to-repository.pdf) | The guide, in English (generated) |
| [docs/linux-packages-rpm-deb-source-to-repository.md](docs/linux-packages-rpm-deb-source-to-repository.md) | Its Markdown source |
| [docs/diagrams/](docs/diagrams/) | Figures, as Graphviz `.dot` sources |
| [docs/style.css](docs/style.css) | Print stylesheet (A4, page numbers) |
| [docs/build-pdf.sh](docs/build-pdf.sh) | Markdown → PDF build script |
| [docs/fr/linux-packages-rpm-deb-source-to-repository.fr.pdf](docs/fr/linux-packages-rpm-deb-source-to-repository.fr.pdf) | Original French version |

## Table of contents

Plan of the document ([PDF](docs/linux-packages-rpm-deb-source-to-repository.pdf)). Links open the matching section of the [Markdown source](docs/linux-packages-rpm-deb-source-to-repository.md).

- [1. Overview](docs/linux-packages-rpm-deb-source-to-repository.md#1-overview)
  - [1.1 Format and Distribution Families](docs/linux-packages-rpm-deb-source-to-repository.md#11-format-and-distribution-families)
  - [1.2 Roles in an Organization](docs/linux-packages-rpm-deb-source-to-repository.md#12-roles-in-an-organization)
- [2. Package Anatomy](docs/linux-packages-rpm-deb-source-to-repository.md#2-package-anatomy)
  - [2.1 RPM Format](docs/linux-packages-rpm-deb-source-to-repository.md#21-rpm-format)
  - [2.2 DEB Format](docs/linux-packages-rpm-deb-source-to-repository.md#22-deb-format)
  - [2.3 pacman and apk Formats](docs/linux-packages-rpm-deb-source-to-repository.md#23-pacman-and-apk-formats)
  - [2.4 Dependency Metadata](docs/linux-packages-rpm-deb-source-to-repository.md#24-dependency-metadata)
  - [2.5 Versions and Comparison Algorithms](docs/linux-packages-rpm-deb-source-to-repository.md#25-versions-and-comparison-algorithms)
- [3. From Source Code to Binary](docs/linux-packages-rpm-deb-source-to-repository.md#3-from-source-code-to-binary)
  - [3.1 Generic Packaging Algorithm](docs/linux-packages-rpm-deb-source-to-repository.md#31-generic-packaging-algorithm)
  - [3.2 Build Systems and How Packaging Invokes Them](docs/linux-packages-rpm-deb-source-to-repository.md#32-build-systems-and-how-packaging-invokes-them)
  - [3.3 Rules Enforced by Distributions](docs/linux-packages-rpm-deb-source-to-repository.md#33-rules-enforced-by-distributions)
  - [3.4 Reproducible Builds](docs/linux-packages-rpm-deb-source-to-repository.md#34-reproducible-builds)
- [4. RPM in Detail](docs/linux-packages-rpm-deb-source-to-repository.md#4-rpm-in-detail)
  - [4.1 Working Directory Tree](docs/linux-packages-rpm-deb-source-to-repository.md#41-working-directory-tree)
  - [4.2 A Complete .spec File](docs/linux-packages-rpm-deb-source-to-repository.md#42-a-complete-spec-file)
  - [4.3 Macros](docs/linux-packages-rpm-deb-source-to-repository.md#43-macros)
  - [4.4 rpmbuild Phases](docs/linux-packages-rpm-deb-source-to-repository.md#44-rpmbuild-phases)
  - [4.5 Subpackages, Debuginfo, and Automatic Dependencies](docs/linux-packages-rpm-deb-source-to-repository.md#45-subpackages-debuginfo-and-automatic-dependencies)
  - [4.6 Scriptlets, Triggers, and Execution Order](docs/linux-packages-rpm-deb-source-to-repository.md#46-scriptlets-triggers-and-execution-order)
  - [4.7 Configuration File Algorithm](docs/linux-packages-rpm-deb-source-to-repository.md#47-configuration-file-algorithm)
- [5. Red Hat, Fedora, and SUSE Ecosystem](docs/linux-packages-rpm-deb-source-to-repository.md#5-red-hat-fedora-and-suse-ecosystem)
  - [5.1 Tools](docs/linux-packages-rpm-deb-source-to-repository.md#51-tools)
  - [5.2 mock: Algorithm of a Clean Build](docs/linux-packages-rpm-deb-source-to-repository.md#52-mock-algorithm-of-a-clean-build)
  - [5.3 Complete Fedora Workflow](docs/linux-packages-rpm-deb-source-to-repository.md#53-complete-fedora-workflow)
  - [5.4 Upstream Automation with Packit](docs/linux-packages-rpm-deb-source-to-repository.md#54-upstream-automation-with-packit)
  - [5.5 CentOS Stream, RHEL, and Rebuilds](docs/linux-packages-rpm-deb-source-to-repository.md#55-centos-stream-rhel-and-rebuilds)
  - [5.6 SUSE and openSUSE](docs/linux-packages-rpm-deb-source-to-repository.md#56-suse-and-opensuse)
- [6. DEB in Detail](docs/linux-packages-rpm-deb-source-to-repository.md#6-deb-in-detail)
  - [6.1 The debian/ Directory](docs/linux-packages-rpm-deb-source-to-repository.md#61-the-debian-directory)
  - [6.2 dpkg-buildpackage Step by Step](docs/linux-packages-rpm-deb-source-to-repository.md#62-dpkg-buildpackage-step-by-step)
  - [6.3 The dh Sequence](docs/linux-packages-rpm-deb-source-to-repository.md#63-the-dh-sequence)
  - [6.4 Source Formats and Patches](docs/linux-packages-rpm-deb-source-to-repository.md#64-source-formats-and-patches)
  - [6.5 Libraries: shlibs, symbols, and the dpkg-shlibdeps Algorithm](docs/linux-packages-rpm-deb-source-to-repository.md#65-libraries-shlibs-symbols-and-the-dpkg-shlibdeps-algorithm)
  - [6.6 Maintainer Scripts and the dpkg Algorithm](docs/linux-packages-rpm-deb-source-to-repository.md#66-maintainer-scripts-and-the-dpkg-algorithm)
- [7. Debian and Ubuntu Ecosystem](docs/linux-packages-rpm-deb-source-to-repository.md#7-debian-and-ubuntu-ecosystem)
  - [7.1 Tools](docs/linux-packages-rpm-deb-source-to-repository.md#71-tools)
  - [7.2 git-buildpackage: DEP-14 Layout](docs/linux-packages-rpm-deb-source-to-repository.md#72-git-buildpackage-dep-14-layout)
  - [7.3 Clean Build with sbuild](docs/linux-packages-rpm-deb-source-to-repository.md#73-clean-build-with-sbuild)
  - [7.4 From the Maintainer's Repository to Debian Stable](docs/linux-packages-rpm-deb-source-to-repository.md#74-from-the-maintainers-repository-to-debian-stable)
  - [7.5 Ubuntu and Launchpad](docs/linux-packages-rpm-deb-source-to-repository.md#75-ubuntu-and-launchpad)
- [8. Open Build Service (OBS) and OBS Light](docs/linux-packages-rpm-deb-source-to-repository.md#8-open-build-service-obs-and-obs-light)
  - [8.1 Architecture](docs/linux-packages-rpm-deb-source-to-repository.md#81-architecture)
  - [8.2 Concepts](docs/linux-packages-rpm-deb-source-to-repository.md#82-concepts)
  - [8.3 Scheduler Algorithm](docs/linux-packages-rpm-deb-source-to-repository.md#83-scheduler-algorithm)
  - [8.4 Workflow with osc](docs/linux-packages-rpm-deb-source-to-repository.md#84-workflow-with-osc)
  - [8.5 A Single Project, RPM and DEB](docs/linux-packages-rpm-deb-source-to-repository.md#85-a-single-project-rpm-and-deb)
  - [8.6 OBS Light and Other Variants](docs/linux-packages-rpm-deb-source-to-repository.md#86-obs-light-and-other-variants)
- [9. Other Distributions](docs/linux-packages-rpm-deb-source-to-repository.md#9-other-distributions)
  - [9.1 Arch Linux: PKGBUILD and makepkg](docs/linux-packages-rpm-deb-source-to-repository.md#91-arch-linux-pkgbuild-and-makepkg)
  - [9.2 Alpine: APKBUILD and abuild](docs/linux-packages-rpm-deb-source-to-repository.md#92-alpine-apkbuild-and-abuild)
  - [9.3 Gentoo: ebuild and Portage](docs/linux-packages-rpm-deb-source-to-repository.md#93-gentoo-ebuild-and-portage)
  - [9.4 NixOS and Guix: Functional Packaging](docs/linux-packages-rpm-deb-source-to-repository.md#94-nixos-and-guix-functional-packaging)
  - [9.5 Void, Slackware, and Others](docs/linux-packages-rpm-deb-source-to-repository.md#95-void-slackware-and-others)
  - [9.6 Embedded: Yocto/BitBake and Buildroot](docs/linux-packages-rpm-deb-source-to-repository.md#96-embedded-yoctobitbake-and-buildroot)
  - [9.7 Recipe Comparison](docs/linux-packages-rpm-deb-source-to-repository.md#97-recipe-comparison)
- [10. Multi-Format Tools and Universal Formats](docs/linux-packages-rpm-deb-source-to-repository.md#10-multi-format-tools-and-universal-formats)
  - [10.1 Multi-Format Generators](docs/linux-packages-rpm-deb-source-to-repository.md#101-multi-format-generators)
  - [10.2 Universal Formats](docs/linux-packages-rpm-deb-source-to-repository.md#102-universal-formats)
  - [10.3 Choosing](docs/linux-packages-rpm-deb-source-to-repository.md#103-choosing)
- [11. Repositories](docs/linux-packages-rpm-deb-source-to-repository.md#11-repositories)
  - [11.1 RPM Repository (rpm-md)](docs/linux-packages-rpm-deb-source-to-repository.md#111-rpm-repository-rpm-md)
  - [11.2 APT Repository](docs/linux-packages-rpm-deb-source-to-repository.md#112-apt-repository)
  - [11.3 Repository Management Tools](docs/linux-packages-rpm-deb-source-to-repository.md#113-repository-management-tools)
  - [11.4 Client-Side Resolution Algorithm](docs/linux-packages-rpm-deb-source-to-repository.md#114-client-side-resolution-algorithm)
- [12. Signing and Chain of Trust](docs/linux-packages-rpm-deb-source-to-repository.md#12-signing-and-chain-of-trust)
  - [12.1 Signing in Practice](docs/linux-packages-rpm-deb-source-to-repository.md#121-signing-in-practice)
  - [12.2 Signing at Scale](docs/linux-packages-rpm-deb-source-to-repository.md#122-signing-at-scale)
  - [12.3 Key Lifecycle](docs/linux-packages-rpm-deb-source-to-repository.md#123-key-lifecycle)
- [13. Professional CI/CD and Supply Chain](docs/linux-packages-rpm-deb-source-to-repository.md#13-professional-cicd-and-supply-chain)
  - [13.1 Reference Pipeline](docs/linux-packages-rpm-deb-source-to-repository.md#131-reference-pipeline)
  - [13.2 Multi-Distribution GitLab CI Example](docs/linux-packages-rpm-deb-source-to-repository.md#132-multi-distribution-gitlab-ci-example)
  - [13.3 Software Supply Chain](docs/linux-packages-rpm-deb-source-to-repository.md#133-software-supply-chain)
- [14. Workflow Comparison and Tool Choice](docs/linux-packages-rpm-deb-source-to-repository.md#14-workflow-comparison-and-tool-choice)
  - [14.1 Official Workflows Side by Side](docs/linux-packages-rpm-deb-source-to-repository.md#141-official-workflows-side-by-side)
  - [14.2 Decision Tree for a Team](docs/linux-packages-rpm-deb-source-to-repository.md#142-decision-tree-for-a-team)
  - [14.3 Recommendations by Context](docs/linux-packages-rpm-deb-source-to-repository.md#143-recommendations-by-context)
- [15. Best Practices and Troubleshooting](docs/linux-packages-rpm-deb-source-to-repository.md#15-best-practices-and-troubleshooting)
  - [15.1 Best Practices](docs/linux-packages-rpm-deb-source-to-repository.md#151-best-practices)
  - [15.2 Common Build Errors](docs/linux-packages-rpm-deb-source-to-repository.md#152-common-build-errors)
  - [15.3 Common Installation Errors](docs/linux-packages-rpm-deb-source-to-repository.md#153-common-installation-errors)
- [16. Glossary](docs/linux-packages-rpm-deb-source-to-repository.md#16-glossary)
- [17. Index](docs/linux-packages-rpm-deb-source-to-repository.md#17-index)
- [18. Reference Links](docs/linux-packages-rpm-deb-source-to-repository.md#18-reference-links)

## Building the PDF

```sh
docs/build-pdf.sh                       # -> docs/linux-packages-rpm-deb-source-to-repository.pdf
docs/build-pdf.sh SOURCE.md OUTPUT.pdf  # any other Markdown file
PDF_ENGINE=weasyprint docs/build-pdf.sh # force WeasyPrint instead of Chrome
```

The pipeline is:

1. `docs/diagrams/*.dot` → SVG with Graphviz `dot`;
2. Markdown + `style.css` → self-contained HTML with pandoc (table of contents,
   syntax highlighting, embedded figures);
3. HTML → PDF with headless Chrome/Chromium (≥ 131 for page numbers), or
   WeasyPrint as a fallback.

Intermediate files go to `docs/build/` (ignored by git).

### Requirements

| Tool | Debian/Ubuntu package |
| :--- | :--- |
| pandoc ≥ 2.9 | `pandoc` |
| Graphviz | `graphviz` |
| Chrome/Chromium, or WeasyPrint | `chromium` / `google-chrome-stable`, or `weasyprint` |
| DejaVu fonts | `fonts-dejavu` |
