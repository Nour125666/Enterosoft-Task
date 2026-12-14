# Task 1 - Gentoo VM and custom kernel

I installed Gentoo amd64 in QEMU on Ubuntu WSL2, built my own kernel, and booted it from the VM disk. I used the VS Code terminal over SSH for the installation.

## Boot result

| Check | Result |
| --- | --- |
| `uname -r` | `6.18.65-gentoo-enterosoft` |
| `findmnt -no SOURCE,FSTYPE /` | `/dev/vda1 ext4` |
| `ps -p 1 -o comm=` | `systemd` |

![Gentoo booted the custom kernel with an ext4 root filesystem and systemd as PID 1](boot.png)

[Kernel configuration](kernel.config) · [Command walkthrough (PDF)](Enterosoft_Task_1_Gentoo_VM_Commands.pdf)

## What I chose and why

- **Gentoo profile and init.** The systemd Stage 3 selected `default/linux/amd64/23.0/systemd`. I kept that setup and checked that systemd was PID 1 after boot. OpenRC was the other init option for this task.
- **Portage and GRUB.** I set `grub_platforms_pc -grub_platforms_efi-64` for `sys-boot/grub` because this VM boots in BIOS mode. I used one MBR partition and had GRUB pass the root partition's PARTUUID to Linux.
- **Kernel.** I built in the VirtIO storage support, MBR partition parser and ext4 support so Linux could mount the root filesystem directly. An alternative was to put early storage drivers in modules and have an initramfs load them before mounting root.
- **Source-based builds.** Gentoo's USE flags let me choose package features at build time. A binary distribution normally ships packages with those choices already made. For an embedded system, building from source can help cut unused features and dependencies, and it adds build time and update testing.

## Threat model

This is a local VM lab, and the main risks I considered were modified downloads and exposure of the temporary root SSH session. I verified the ISO and Stage 3 signatures and bound the SSH forward to `127.0.0.1`. Someone with write access to the WSL2 host or the qcow2 file can still change the installed guest.

## Commands and explanations

Expand each section to see the commands in order. Keep the ISO and qcow2 in the VM directory on the host. These commands use my original WSL2 checkout at `~/dev/enterosoft-embedded-security`. If your checkout is elsewhere, use its path for the `repo` and `task` variables.

<details>
<summary>Set up WSL2 and verify the ISO</summary>

### 1. Prepare the workspace

Create the project repository and install the necessary tools.

**Ubuntu WSL2 host**

```bash
repo="$HOME/dev/enterosoft-embedded-security"
vm="$HOME/vm/enterosoft-gentoo"
mkdir -p "$repo/task-01-gentoo-vm" "$vm/iso" "$vm/disk"
git -C "$repo" init
command -v qemu-system-x86_64 qemu-img git curl gpg ssh
```

**Ubuntu WSL2 host if tools are missing**

```bash
sudo apt update && sudo apt install git qemu-system-x86 qemu-utils \
  curl gnupg openssh-client
```

Create the 48 GiB VM disk and check the image format and KVM access.

**Ubuntu WSL2 host**

```bash
disk="$vm/disk/gentoo.qcow2"
if [ ! -e "$disk" ] && [ ! -L "$disk" ]; then
    qemu-img create -f qcow2 "$disk" 48G
fi
qemu-img info "$disk"
test -r /dev/kvm && test -w /dev/kvm && echo "KVM accessible"
```

### 2. Verify the installer ISO

Download the original amd64 ISO and its detached signature and verify it against Gentoo's weekly release key.

**Ubuntu WSL2 host**

```bash
cd "$vm/iso" &&
build=20261129T170102Z &&
iso="install-amd64-minimal-${build}.iso" &&
mirror="https://distfiles.gentoo.org/releases/amd64/autobuilds/$build" &&
key=13EBBDBEDE7A12775DFDB1BABB572E0E2D182910 &&
curl -fLO "$mirror/$iso.asc" && curl -fLO "$mirror/$iso" &&
gpg --keyserver hkps://keys.gentoo.org --recv-keys "$key" &&
gpg --assert-signer "$key" --verify "$iso.asc" "$iso"
```

These are the versions I used. If a download has moved, use a current Gentoo build and verify its signature.

</details>

<details>
<summary>Boot the live installer and connect over SSH</summary>

### 3. Start QEMU and verify the guest

Boot QEMU from the verified ISO image with the existing qcow2 attached.

**Ubuntu WSL2 host**

```bash
vm="$HOME/vm/enterosoft-gentoo"
qemu-system-x86_64 \
  -machine q35,accel=kvm -cpu host -smp 4 -m 4G \
  -drive "file=$vm/disk/gentoo.qcow2,format=qcow2,if=virtio" \
  -cdrom "$vm/iso/install-amd64-minimal-20261129T170102Z.iso" \
  -boot order=c,once=d \
  -nic user,model=virtio-net-pci,hostfwd=tcp:127.0.0.1:2223-:22 \
  -display gtk
```

Check that the guest can see the disk, has a network address and route, and can resolve Gentoo's mirror. I used `loadkeys fr` for my own convenience.

**Gentoo live guest in the QEMU console**

```bash
lsblk -o NAME,SIZE,TYPE,MODEL
ip -br addr
ip route
getent hosts distfiles-cdn.gentoo.org
```

### 4. Connect from a second terminal

Set a temporary root password and start SSH. I'm working from VS Code, so I want to access the guest from VS Code's terminal. Check that the SSH fingerprint matches what you see in the QEMU console.

**Gentoo live guest in the QEMU console**

```bash
passwd
/etc/init.d/sshd start
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

**Ubuntu WSL2 host in a second terminal**

```bash
ssh -p 2223 root@127.0.0.1
```

**If the SSH key changes after restarting the ISO.** Verify the new fingerprint in the QEMU console, then clear the old entry with `ssh-keygen -R '[127.0.0.1]:2223'` and reconnect. For connection refused, check the QEMU port forward and the live SSH service.

</details>

<details>
<summary>Partition the disk and install Stage 3</summary>

### 5. Partition the new virtual disk

**Fresh install only.** Confirm `/dev/vda` is the empty 48 GiB lab disk. If Gentoo is already installed, use the chroot or config export steps below.

Use fdisk to make one Linux primary partition covering the available disk space. Write the table so the kernel creates `/dev/vda1`.

**Gentoo live guest**

```bash
fdisk /dev/vda
```

In fdisk, use `o` for a DOS/MBR label if needed. Enter `n`, `p`, `1`, then press Enter twice for the default sectors. Use `p` to inspect the table and `w` to save it.

Confirm the partition appeared, format it as ext4, and mount it where we'll install Gentoo.

**Gentoo live guest**

```bash
lsblk /dev/vda
mkfs.ext4 /dev/vda1 &&
mkdir -p /mnt/gentoo &&
mount /dev/vda1 /mnt/gentoo &&
findmnt /mnt/gentoo
```

### 6. Verify and unpack the Gentoo userspace

Use the mounted partition as the destination. Verify the systemd Stage 3 archive before extracting it.

**Gentoo live guest**

```bash
findmnt /mnt/gentoo &&
cd /mnt/gentoo &&
stage=stage3-amd64-systemd-20261206T170153Z.tar.xz &&
mirror=https://distfiles-cdn.gentoo.org/releases/amd64/autobuilds &&
mirror="$mirror/20261206T170153Z" &&
signer=534E4209AB49EEE1C19D96162C44695DB9F6043D &&
curl -fLO "$mirror/$stage" && curl -fLO "$mirror/$stage.asc" &&
gpg --import /usr/share/openpgp-keys/gentoo-release.asc &&
gpg --assert-signer "$signer" --verify "$stage.asc" "$stage" &&
tar xpf "$stage" --xattrs-include='*.*' --numeric-owner &&
ls -ld etc proc && cat etc/os-release
```

</details>

<details>
<summary>Enter the chroot and configure Linux</summary>

### 7. Enter Gentoo and sync Portage

Copy the DNS settings and enter Gentoo. If you restarted the live guest, remount `/dev/vda1` at `/mnt/gentoo` first.

**Gentoo live guest**

```bash
findmnt /mnt/gentoo &&
cp -L /etc/resolv.conf /mnt/gentoo/etc/ &&
arch-chroot /mnt/gentoo
```

Inspect the installed userspace, sync Portage, and install the kernel sources.

**Gentoo chroot**

```bash
export PS1="(chroot) $PS1"
cat /etc/os-release && uname -r
emerge-webrsync && eselect profile show && eselect news list &&
emerge --ask =sys-kernel/gentoo-sources-6.18.65 &&
eselect kernel list
```

If you use a different kernel version, update the source path and expected release.

### 8. Set the kernel options

Set the kernel options. Check that all seven built-in options are printed and the release is `6.18.65-gentoo-enterosoft`.

**Gentoo chroot**

```bash
cd /usr/src/linux-6.18.65-gentoo &&
(test -f .config || make defconfig) &&
scripts/config \
  --enable GENTOO_LINUX --enable GENTOO_LINUX_UDEV \
  --enable GENTOO_LINUX_PORTAGE --enable GENTOO_LINUX_INIT_SYSTEMD \
  --enable PCI --enable VIRTIO_PCI --enable VIRTIO_BLK \
  --enable VIRTIO_NET --enable EXT4_FS --enable MSDOS_PARTITION \
  --enable DEVTMPFS --enable DEVTMPFS_MOUNT --enable MODULES \
  --set-str LOCALVERSION "-enterosoft" --disable LOCALVERSION_AUTO &&
make olddefconfig &&
grep -E '^CONFIG_(GENTOO_LINUX_INIT_SYSTEMD|VIRTIO_PCI|'\
'VIRTIO_BLK|VIRTIO_NET|EXT4_FS|MSDOS_PARTITION|DEVTMPFS_MOUNT)=y$' .config &&
grep -Fx 'CONFIG_LOCALVERSION="-enterosoft"' .config &&
make prepare && make -s kernelrelease
```

</details>

<details>
<summary>Build the kernel and install GRUB</summary>

### 9. Compile and install

Build the kernel with two jobs for a faster build, then install the kernel, modules, and config.

**Gentoo chroot in the kernel source directory**

```bash
set -o pipefail
make -j2 2>&1 | tee /root/task1-kernel-build.log && {
    release=$(make -s kernelrelease) &&
    make modules_install &&
    install -Dm644 arch/x86/boot/bzImage "/boot/vmlinuz-$release" &&
    install -Dm644 .config "/boot/config-$release" &&
    ls -lh "/boot/vmlinuz-$release" "/boot/config-$release" &&
    ls -ld "/lib/modules/$release"
}
```

### 10. Set the root mount and BIOS bootloader

Add the ext4 root filesystem UUID to fstab, set the root password, and select BIOS GRUB with a package-specific Portage setting. If fstab already has a root entry, start at `findmnt`.

**Gentoo chroot**

```bash
root_uuid=$(blkid -s UUID -o value /dev/vda1) &&
test -n "$root_uuid" &&
printf 'UUID=%s / ext4 defaults 0 1\n' "$root_uuid" >> /etc/fstab
findmnt --fstab --evaluate --mountpoint /
passwd
mkdir -p /etc/portage/package.use
printf '%s\n' 'sys-boot/grub grub_platforms_pc -grub_platforms_efi-64' \
  > /etc/portage/package.use/task01-grub
emerge --ask --verbose sys-boot/grub
```

Set the GRUB configuration values below in `/etc/default/grub` so GRUB uses the root partition's PARTUUID.

**In `/etc/default/grub`**

```ini
GRUB_DISABLE_LINUX_UUID=true
GRUB_DISABLE_LINUX_PARTUUID=false
```

Install BIOS GRUB on the whole disk, generate its menu, and check that the kernel filename and root PARTUUID match.

**Gentoo chroot**

```bash
grub-install --target=i386-pc /dev/vda &&
grub-mkconfig -o /boot/grub/grub.cfg &&
blkid -s PARTUUID -o value /dev/vda1 &&
grep -E '^[[:space:]]*linux[[:space:]]' /boot/grub/grub.cfg
```

</details>

<details>
<summary>Boot from disk and verify</summary>

### 11. Exit the installer and boot the installed system

Exit the installer. Run `exit` from the chroot, then unmount and power off from the live shell.

**Gentoo live guest after exiting the chroot**

```bash
cd /
umount -R /mnt/gentoo && poweroff
```

Start QEMU again with the same disk. Log in as root with the password set in the chroot.

**Ubuntu WSL2 host**

```bash
vm="$HOME/vm/enterosoft-gentoo"
qemu-system-x86_64 \
  -machine q35,accel=kvm -cpu host -smp 4 -m 4G \
  -drive "file=$vm/disk/gentoo.qcow2,format=qcow2,if=virtio" \
  -boot order=c -nic user,model=virtio-net-pci -display gtk
```

### 12. Capture the boot evidence

Capture the boot evidence and check where the kernel config is saved.

**Installed Gentoo VM**

```bash
uname -r
findmnt -no SOURCE,FSTYPE /
ps -p 1 -o comm=
ls -l "/boot/config-$(uname -r)"
```

</details>

<details>
<summary>Export the kernel config</summary>

### 13. Copy the config to Ubuntu WSL2

Shut down the installed VM first. Boot the live ISO again using the QEMU command in **Boot the live installer and connect over SSH** and the same qcow2. Mount the installed partition read-only and start SSH so you can copy the config to Ubuntu WSL2.

**Gentoo live guest in the QEMU console**

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
mkdir -p /mnt/gentoo &&
mount -o ro /dev/vda1 /mnt/gentoo &&
ls -l /mnt/gentoo/boot/config-6.18.65-gentoo-enterosoft
passwd
/etc/init.d/sshd start
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Copy the kernel config from the Gentoo guest to Ubuntu WSL2. Check that the SSH fingerprint matches and that the copied config has the `-enterosoft` suffix. If the host key changed, check **Boot the live installer and connect over SSH**.

**Ubuntu WSL2 host in a second terminal**

```bash
task="$HOME/dev/enterosoft-embedded-security/task-01-gentoo-vm"
scp -P 2223 \
  root@127.0.0.1:/mnt/gentoo/boot/config-6.18.65-gentoo-enterosoft \
  "$task/kernel.config" &&
grep -Fx 'CONFIG_LOCALVERSION="-enterosoft"' "$task/kernel.config"
```

</details>

## References

- [Gentoo AMD64 Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64)
- [Gentoo release signatures](https://www.gentoo.org/downloads/signatures/)
- [QEMU command-line options](https://www.qemu.org/docs/master/system/qemu-manpage.html)
