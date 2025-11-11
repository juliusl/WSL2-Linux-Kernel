# Build & Release WSL2 Kernel + Modules (with `target_core_user`)

This guide describes how to build a custom WSL2 kernel **and** a matching
`modules.vhdx` so that out-of-tree modules such as `target_core_user` can be
loaded automatically. It also shows how to publish both artifacts via GitHub
Releases.

---

## 1. Clone & Sync Sources

```bash
# Clone your fork of the WSL2 kernel
git clone https://github.com/<you>/WSL2-Linux-Kernel.git
cd WSL2-Linux-Kernel

# (Optional) Sync with upstream Microsoft kernel
git remote add upstream https://github.com/microsoft/WSL2-Linux-Kernel.git
git fetch upstream
git merge upstream/linux-msft-wsl-$(uname -r | cut -d- -f1)
```

---

## 2. Configure Kernel for `target_core_user`

```bash
# Start from the Microsoft WSL base config
cp Microsoft/config-wsl .config

# Enable SCSI target core and user-space fabric
scripts/config --module CONFIG_TARGET_CORE
scripts/config --module CONFIG_TCM_USER
scripts/config --enable CONFIG_SCSI
scripts/config --enable CONFIG_SCSI_COMMON
scripts/config --enable CONFIG_BLK_DEV
```

Verify with:

```bash
grep TCM .config
```

Alternatively run `make menuconfig` and enable:

```
Device Drivers -> SCSI device support -> SCSI target support ->
  <M> Generic Target Core Mod (TCM)
  <M> TCM user-space fabric module (TCMU)
```

---

## 3. Build Kernel & Modules

```bash
# Build kernel and modules
make -j$(nproc)

# Install compiled modules into staging directory
sudo make INSTALL_MOD_PATH="$PWD/modules" modules_install
```

Installed modules appear under:

```
modules/lib/modules/$(make -s kernelrelease)/
```

---

## 4. Generate the `modules.vhdx` Image

```bash
# Package the modules into a VHDX for WSL2
sudo ./Microsoft/scripts/gen_modules_vhdx.sh \
  "$PWD/modules" \
  "$(make -s kernelrelease)" \
  "modules.vhdx"

# Verify output
ls -lh modules.vhdx arch/x86/boot/bzImage
```

You now have:

* `arch/x86/boot/bzImage` → custom kernel
* `modules.vhdx` → matching module set

Update your Windows `.wslconfig`:

```
[wsl2]
kernel=C:\\Users\\<you>\\wsl\\bzImage
kernelModules=C:\\Users\\<you>\\wsl\\modules.vhdx
```

---

## 5. Automate GitHub Release Uploads

Create `.github/workflows/release.yml`:

```yaml
name: Build and Release WSL2 Kernel + Modules

on:
  push:
    tags:
      - "v*"

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-22.04
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install build dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y \
            build-essential \
            flex \
            bison \
            libssl-dev \
            bc \
            dwarves \
            cpio \
            libncurses-dev \
            lzop \
            qemu-utils

      - name: Prepare kernel configuration
        run: |
          cp Microsoft/config-wsl .config
          scripts/config --module CONFIG_TARGET_CORE
          scripts/config --module CONFIG_TCM_USER
          scripts/config --enable CONFIG_SCSI
          scripts/config --enable CONFIG_SCSI_COMMON
          scripts/config --enable CONFIG_BLK_DEV
          yes "" | make olddefconfig

      - name: Build WSL2 kernel and modules
        run: |
          make -j$(nproc)
          sudo make INSTALL_MOD_PATH="$PWD/modules" modules_install

      - name: Generate modules.vhdx
        run: |
          sudo ./Microsoft/scripts/gen_modules_vhdx.sh \
            "$PWD/modules" "$(make -s kernelrelease)" "modules.vhdx"

      - name: Upload release artifacts
        uses: softprops/action-gh-release@v2
        with:
          files: |
            arch/x86/boot/bzImage
            modules.vhdx
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Tagging the repository (for example, `git tag v1.0.0 && git push origin v1.0.0`)
triggers the workflow, builds the kernel and modules, and attaches both artifacts
to the release.

---

## 6. Activate in WSL

Place `bzImage` and `modules.vhdx` in your Windows directory referenced by
`.wslconfig`, then restart WSL:

```powershell
wsl --shutdown
wsl
```

Verify inside WSL:

```bash
uname -r
lsmod | grep target_core_user
```

You should see output similar to:

```
target_core_user   40960  0
target_core_mod    98304  1 target_core_user
```

You now have a reproducible build and release pipeline for a custom WSL2 kernel
with `target_core_user` support.

