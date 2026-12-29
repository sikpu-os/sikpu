# Sikpu OS: downloads

Sikpu OS is a light operating system for PCs, written in Rust.

This page holds the files of each release: the packages, their notes and their
checksums, and the signed files that Sikpu Update reads. The source code is not
here.

- **Get Sikpu:** <https://sikpous.in/downloads>
- **How to install it:** <https://sikpous.in/docs/install>
- **What does not work yet:** <https://sikpous.in/docs/known-issues>
- **Help, or report a problem:** <https://sikpous.in/support>

## Check a download

Each release has a file `SHA256SUMS.txt`. In the folder with your download:

```sh
sha256sum --check --ignore-missing SHA256SUMS.txt
```

On Windows: `Get-FileHash Sikpu.ova` in PowerShell, and compare the result with
the line in `SHA256SUMS.txt`.

Sikpu checks its own updates by itself: it accepts only files signed with the
key of the Sikpu team, whichever address they come from.
