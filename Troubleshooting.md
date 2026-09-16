# Troubleshooting

**"Windows protected your PC" on first run.**
Expected. The build is unsigned — a code-signing certificate is a recurring cost
that has not been taken on for a free tool. Click **More info → Run anyway**.
Signing proves who published a file; it cannot prove a file is safe. The SHA-256
fingerprint gives you the same integrity guarantee for free, so verify that
instead.

**Antivirus flags the download.**
It may. PyInstaller single-file executables unpack themselves at runtime, which
structurally resembles a packed dropper, and a newly published file has no
reputation yet. UPX compression is explicitly disabled and full version
information is embedded to reduce this. Verify the SHA-256, then report it to
your vendor as a false positive — and please say which scanner, it is useful.

**The icon looks generic in Explorer.**
Windows icon cache, not the build; the icon is embedded at seven sizes. Run
`ie4uinit.exe -show`, or copy the file to a new name to confirm. A fresh
download never shows this.

**The browser opens but the page is unstyled black text.**
The bundled assets did not unpack. Re-download and verify the checksum.

**It will not start at all.**
A dialog names the log file. It is written to `logs/app.log` next to the
executable, falling back to `%LOCALAPPDATA%` if that folder is read-only.

**Port 8000 is already in use.**
Close the other program using it, or close a previous copy of this app that is
still running, and try again.

## Verifying your download

Every release ships a `SHA256SUMS` file. Check the file you received against it
before running:

```
certutil -hashfile BreakthroughSimulator-windows.exe SHA256
```

Compare the result with the line for your file in `SHA256SUMS`. They must match
exactly. If they do not, the file is not the one that was published — delete it.

Each release also ships `requirements-lock.txt`, the exact library versions that
build was compiled from.

---

**Wiki:** [Home](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki) · [The Model](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/The-Model) · [Isotherm Models](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Isotherm-Models) · [Mass Transfer](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Mass-Transfer) · [Adsorbent Presets](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Adsorbent-Presets) · [Using the App](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Using-the-App) · [Limitations](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Limitations) · [Privacy & Security](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Privacy-and-Security) · [Troubleshooting](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Troubleshooting)
