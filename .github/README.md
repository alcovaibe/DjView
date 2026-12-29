# DjView

DjView is a Qt desktop viewer for DjVu documents. It uses [DjVuLibre](https://github.com/alcovaibe/DjVuLibre) to render pages, navigate outlines and search embedded text.

> **Unofficial mirror.** [alcovaibe](https://github.com/alcovaibe) maintains this copy.
> The [upstream repository](https://sourceforge.net/p/djvu/djview-git/) and [bug tracker](https://sourceforge.net/p/djvu/bugs/) are on SourceForge.

[Original README and build instructions](../README) · [Viewer manual](../src/djview.1) · [Translation guide](../README_translations) · [Release history](../NEWS)

## Reading documents

Open a DjVu file in the desktop application to browse thumbnails, scroll continuously or view two pages side by side.
Searching and copying text require a text layer in the document. The browser plug-in described in the original README is intended for legacy browsers.

To create DjVu documents from PDF or PostScript, see [GSDjVu](https://github.com/alcovaibe/GSDjVu).

## History, authorship and license

Léon Bottou [started the Qt 4 viewer](https://github.com/alcovaibe/DjView/commit/a3a58a8541a6df117c2e43b7c480f4dc9a110c2f) in April 2006. The first [DjView 4.0 source archive](https://github.com/alcovaibe/DjView/releases/tag/release.4.0) appeared on 3 February 2007.
The [commit history](https://github.com/alcovaibe/DjView/commits/master/) credits contributors including Barak A. Pearlmutter, Lee Chenhwa and Yuri Chornoivan.

DjView 4 uses [GNU GPL version 2 or later](../COPYING). [COPYRIGHT](../COPYRIGHT) credits Bottou and includes Ross Finlayson’s separate notice for code derived from `tiff2pdf`.

## Using the archive

The notes in [GitHub Releases](https://github.com/alcovaibe/DjView/releases) list the original [SourceForge files](https://sourceforge.net/projects/djvu/files/DjView/) and their upload dates.
Choose the asset whose name matches the release notes. GitHub generates the two **Source code** archives separately from the Git tag.

Save `SHA256SUMS` from the same release alongside your download. With GNU Coreutils, run this command in that directory and look for `OK` next to the filename.

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

**DjView 4.5 for PowerPC.** The archive ending in `ppc-1.zip` is incomplete even though its checksum matches. Use the file ending in `ppc-2.zip` in the [same release](https://github.com/alcovaibe/DjView/releases/tag/release.4.5).

Imported [issues](https://github.com/alcovaibe/DjView/issues?q=is%3Aissue) are a selection from the shared DjVu trackers.
Their descriptions record the original reporter, date and SourceForge link. GitHub timestamps reflect the import.
