# Tunic

**USB-free OS swapper.** Boots an OS installer straight from your disk, with no flash drive
or BIOS changes.

| From | To | How |
| :-- | :-- | :-- |
| **Windows 10/11** | Linux | Open `tunic.exe`: dual boot, erase the disk, or custom |
| **Linux** | Linux | `tunic stage` with a Linux ISO |
| **Linux** | Windows | `tunic stage` with a Windows ISO (needs `rsync` and `wimlib-imagex`) |

Needs a 64-bit UEFI/GPT machine.

After a restart, Fedora's network and server images install by themselves 5 seconds after the boot
menu appears, unless you chose custom. **With "erase the disk", that is when Windows is erased.**
Ubuntu and Mint are only automatic if their image has the older `ubiquity` installer. Linux Mint 27
doesn't: it starts as usual, and you choose the disk in its own installer.

From Linux, choose where `tunic stage` puts the installer:

| Option | Use it when |
| :-- | :-- |
| `--create-on DISK` | The disk has unallocated space |
| `--shrink-root` | It doesn't: this shrinks your btrfs root (LUKS works too), which must be the disk's last partition |
| `--partition DEV` | You have a spare partition to **format** |

Add `--toram` to erase the whole disk: the Linux installer then runs from memory, not the disk.

> [!WARNING]
> **Back up first.** Tunic changes partitions and bootloaders and can destroy data. This
> rewrite has not been through a real install yet, so try it in a VM or on a spare machine.

## CLI

Add `--dry-run` to preview without changing anything.

**Linux**

```bash
sudo ./tunic list-space                                  # find free space
sudo ./tunic stage distro.iso --create-on /dev/nvme0n1   # boot this ISO next
sudo ./tunic stage distro.iso --shrink-root --toram      # or make room, and run from memory
sudo ./tunic cleanup                                     # remove what stage added
```

**Windows**, in an administrator PowerShell

```powershell
.\tunic.exe install --iso fedora.iso --mode dual --dry-run | Out-Host
.\tunic.exe uninstall --dry-run | Out-Host
```

`tunic help` lists every command.

## Build

1. Install [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23) and Clang/LLD.
   On Windows, also the MSVC Build Tools and Windows SDK.
2. Then:

   ```bash
   blood pkg fetch
   blood build
   ```

On Windows, keep `files/` next to `tunic.exe`.

## Thanks

Tunic was created by [Michael Slattery](https://github.com/mikeslattery/tunic). This is a
rewrite of that project with expanded capabilities, and it would not exist without the original.

---

Copyright (c) 2020 Michael Slattery and contributors. [GPL-3.0](LICENSE), with no warranty.
