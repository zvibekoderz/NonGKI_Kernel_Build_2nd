# OnePlus 9R UniXNU — Stage 1 UEFI test guide

## Purpose and hard limits

Stage 1 tests only the OnePlus 9R (`lemonades`, SM8250-AC) UEFI/BootShim path.
Success means the UniXNU menu appears and its navigation/restart controls work.
It does **not** mean XNU, iOS, or iPadOS has booted.

This package does not contain an IPSW, an iOS/iPadOS root filesystem, or a
`userdata` image. Do not create or flash one during this test. Do not flash
`prelink-source-kernel.macho` as an Android boot image.

**The firmware is host-built but has not been verified on OP9R hardware.**
The reference bring-up variant is 12 GiB RAM / 256 GiB storage. Other variants
need their memory map reviewed first.

## Package contents

- `Mu-lemonades-0.img`: Android header-v2 boot image containing BootShim and
  the UEFI firmware volume; no ramdisk.
- `SILICIUM_UEFI.fd`: the same 3 MiB UEFI firmware volume, for diagnostics.
- `boot.json`: packer checksums and layout report.
- `SHA256SUMS.txt`: checksums for those three inputs and this guide.
- This guide.

The producing workflow was:
https://github.com/zvibekoderz/NonGKI_Kernel_Build_2nd/actions/runs/48057765818

## Required preparation

Do not continue unless every item is true:

- [ ] The phone is a OnePlus 9R (`lemonades`), with `kona` and `SM8250`
      confirmed in Android.
- [ ] Its bootloader is unlocked.
- [ ] You have a verified backup of the stock `boot_b` image and a working
      recovery/restore path. Test restoring access to recovery **before**
      testing this image.
- [ ] You have another copy of your current working Lunaris ROM and personal
      data backup.
- [ ] OrangeFox or another recovery with root ADB and `/sys/fs/pstore` access
      works. The reference project used OrangeFox R12.0 OPKONA V34.
- [ ] A computer with working `fastboot` and `adb` is available.
- [ ] You understand that the OP9R ABL reportedly rejects `fastboot boot`, so
      the upstream test path writes `boot_b`.
- [ ] You accept the possibility of a bootloop and know how to restore the
      stock image immediately.

Keep the existing Lunaris + BakaSU setup as the primary working system. Do not
test if it is your only unbacked-up installation.

## Preflight verification

1. Extract the stage-1 bundle and verify its files:

   ```sh
   sha256sum -c SHA256SUMS.txt
   ```

2. Confirm the boot image is Android header v2:

   ```sh
   python3 - <<'PY'
   import struct
   image = open('Mu-lemonades-0.img', 'rb').read()
   assert image[:8] == b'ANDROID!'
   assert struct.unpack_from('<I', image, 40)[0] == 2
   print('Android header v2 confirmed')
   PY
   ```

3. Check the current slot and save the output:

   ```sh
   fastboot getvar current-slot
   ```

   The commands below are **only** for a device currently on `_b` whose stock
   `boot_b` backup has already been verified. If the output is `_a`, stop and
   obtain slot-specific instructions instead of substituting `boot_a` blindly.

4. Verify that recovery can read pstore:

   ```sh
   adb shell 'ls -l /sys/fs/pstore'
   ```

## Run the UEFI-only test

Only after all preparation above:

```sh
fastboot flash boot_b Mu-lemonades-0.img
fastboot reboot
```

Do not flash `userdata`, `vendor_boot`, `dtbo`, `vbmeta`, modem, persist, or any
other partition. Do not run an iOS/iPadOS root-image builder.

### Expected observations

- BootShim may first paint the inherited splash red, then green after copying
  the firmware volume.
- The target result is the UniXNU menu over the inherited framebuffer.
- Volume buttons should move the selection; a short power press should confirm.
- Use the menu's **Restart** entry to return to Android/recovery if it works.

Record a photo/video of the screen and note whether each control works. Do not
select payload/XNU entries during the first test.

## Collect logs and restore

Boot into the already-working recovery and collect all available console files:

```sh
adb wait-for-device
adb shell 'for f in /sys/fs/pstore/console-ramoops*; do
  echo "===== $f ====="
  cat "$f"
done' > stage1-console.txt
adb shell 'ls -l /sys/fs/pstore' > stage1-pstore-files.txt
```

Restore the verified stock image:

```sh
fastboot flash boot_b backups/boot_b.img
fastboot reboot
```

Keep `stage1-console.txt`, `stage1-pstore-files.txt`, your screen recording,
and the exact artifact checksums for review.

## Interpreting the result

| Observation | Likely meaning | Action |
| --- | --- | --- |
| Stock splash only; no `LEM0`/`LEM1` | ABL never entered BootShim | Restore; retain logs and header details |
| `LEM0` but no `LEM1` | BootShim started; FD copy failed | Restore; report the log |
| `LEM1` but no UniXNU output | UEFI SEC stopped before its first checkpoint | Restore; report the last checkpoint |
| UniXNU menu appears | Stage 1 display milestone reached | Test volume/power navigation and Restart |
| Bootloop or repeated reset | Incompatible image/layout or early fault | Restore immediately and review logs |

Do not proceed to XNU payload or storage testing until the stage-1 result has
been reviewed. Later stages can replace `userdata` and erase Android data.

## Reference checksums

- `Mu-lemonades-0.img`:
  `aa709ec3494cb27ca7e49555e36504514941e2036276b9fb13abbb84686daa9a`
- `SILICIUM_UEFI.fd`:
  `0fb9bc343a3eba22d0b797ca64f7fb4b2bb25cb195c1f8ff40d11c63a5659066`

The bundle's `SHA256SUMS.txt` also covers `boot.json` and this guide.
