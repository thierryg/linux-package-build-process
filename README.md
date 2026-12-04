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
