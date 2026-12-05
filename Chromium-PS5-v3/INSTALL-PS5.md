# Installing Chromium-PS5 v3 on a PS5

## 0. What you need first

| Thing | Notes |
|---|---|
| PS5 with homebrew enabled | kstuff / payload manager running (upstream targets firmware 4.00+, kstuff required) |
| ShadowMountPlus **1.7+** | the payload that mounts `.ffpkg` images; it scans `/data/homebrew/` and `/mnt/usbN/homebrew/` |
| A way to copy files | FTP (e.g. ftpsrv payload) or a USB drive |
| `Chromium-PS5-v3.7z` | reassembled from the 10 parts (see JOIN-PARTS.md) |

Check the archive first — do not skip:

    size:   205,481,394 bytes
    sha256: 39180332e6c5f45b4171d4dbe6040c293efa219b87068532081095df1756a3f3

## 1. Extract on your PC

Any 7-Zip (7-Zip, Keka, `7zz x`).  You only need one file from inside:

    Chromium-PS5-v3/image/CHRM00000.ffpkg      (349,437,952 bytes)

That is the whole browser: engine, Sony runtime, profile, icon. Everything
else in the archive is source, tools and docs for rebuilding/verifying.

## 2. Copy the image to the console

Pick ONE location:

    /data/homebrew/CHRM00000.ffpkg          <- internal drive (recommended)

    /mnt/usbN/homebrew/CHRM00000.ffpkg      <- USB drive (N = 0,1,2...)

Rules that matter:
- keep the exact filename `CHRM00000.ffpkg` (ShadowMountPlus matches the
  TITLE_ID in the name);
- create the `homebrew` folder if it does not exist;
- the file is 333 MiB, plus the mount needs slack — keep at least
  ~500 MB free on the target.

FTP example (ftpsrv default port 2121):

    ftp> put CHRM00000.ffpkg /data/homebrew/CHRM00000.ffpkg

## 3. Mount and launch

1. Make sure the **ShadowMountPlus** payload is loaded (payload manager /
   autoload).
2. It scans `/data/homebrew/` at start. If you copied the image *after*
   loading it, reload the payload (or use its rescan option).
3. The browser appears on the PS5 home screen with the Chromium PS5 icon.
4. Launch it. First start takes a while (profile is created).

**It browses immediately.** The image ships with the stock DNS resolver
plus the v2 performance/privacy profile — no extra payload is required
for normal use.

## 4. Optional: enforced DNS (dnsd)

Only do this if you want the policy-filtered DNS (nanoDNS-style blocking).

1. Copy the payload and its config:

       Chromium-PS5-v3/elf/dnsd.elf          ->  /data/pldmgr/payloads/local/dnsd/
       Chromium-PS5-v3/policy/dnsd.ini       ->  /data/chromium-ps5/dnsd.ini

   (`dnsd` creates `/data/chromium-ps5/` itself and logs to
   `/data/chromium-ps5/dnsd.log`.)

2. Start `dnsd` from the payload manager and confirm it is up:

       /data/chromium-ps5/dnsd.log   should say "listening on 127.0.0.1:53"

3. Point the browser at it: edit the mounted image's `assets/config.ini`
   and uncomment the two lines in the "DNS enforcement" block:

       dns = 127.0.0.1
       dns2 = 127.0.0.1

   Or rebuild the image on your PC with the flag instead (2 minutes):

       tools/ffpkg/build_ffpkg.sh CHRM00000.zip ./out --with-dnsd

4. Restart the browser. Order matters: **start dnsd before the browser.**

If you enable this and pages stop loading, dnsd is not running or died —
start it, or comment the two `dns` lines again to go back to the stock
resolver.

## 5. Tweaking performance

All of it lives in the image's `assets/config.ini` (mount, edit, restart
the app):

| key | default | when to change |
|---|---|---|
| `kernel.mem` | 1024 | app killed at start or console unstable -> 768 |
| `cpus` | 6 | UI feels sluggish in-game -> 4 |
| `raster.threads` | 6 | tearing/stutter -> 4 |
| `args.extra` | v2 switch set | remove flags one by one if a site misbehaves |

`docs/TUNING-PERFORMANCE.md` inside the archive has the reasoning for
each value.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| No new icon after mounting | filename must be `CHRM00000.ffpkg`; folder must be `homebrew`; reload ShadowMountPlus |
| Mount fails / app crashes instantly | not enough free space on the target volume; free ~500 MB |
| Black screen, then closes | lower `kernel.mem` to 768 and restart |
| Pages do not load at all | you enabled `dns = 127.0.0.1` but dnsd is not running — start it or revert the lines |
| DNS blocks a site you need | add an `override`/`exception` entry in `/data/chromium-ps5/dnsd.ini`, restart dnsd |
| Want to update Chromium inside the image | `tools/check_guest_chromium_version.sh` + `docs/UPDATING-CHROMIUM.md` (audit path; apt --only-upgrade inside a mounted guest) |

## 7. Uninstall

Stop the app, unmount the image in ShadowMountPlus, delete
`/data/homebrew/CHRM00000.ffpkg`. Nothing else is installed — the image is
self-contained and writes only its browser profile inside itself (plus
`/data/chromium-ps5/` if you used dnsd).

## 8. Honest status

The image is structurally correct and verified three ways (UFS2 writer
re-read, independent fsck-style checker, SHA-256 manifest) and rebuilds
byte-identically. It has **not** been run on retail hardware by its
builder — treat the first launch as the real test. If something goes
wrong, the log channels are `log.APP` / `log.NET` in `config.ini`, and
they tell you what the runtime is doing.
