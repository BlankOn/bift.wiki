Welcome to the bift wiki!

### UEFI / OVMF

The UEFI emulation on Qemu require a OVMF binary from Intel's Tianocore project. On Debian (or it derivative) system, the binary can be found in `ovmf` package and placed at `/usr/share/qemu/OVMF.fd` after it's installed. 

This option need to be attached to Qemu command : 

```-bios /usr/share/qemu/OVMF.fd```


### Boot paused on probing floppy device

The current BlankOn system won't boot properly if the there is no floppy device and it's enabled on BIOS/UEFI. This is a common problem on Debian and derivative (Ubuntu has fix it). On a physical PC, the only workaround is disabling the floppy in BIOS. So, the Qemu need to be run with a stratch configuration with `-nodefaults` option.

Example qemu configuration used in `bift` :  

```
qemu-system-x86_64 -nodefaults -boot d -cdrom tambora-desktop-amd64.iso -drive file=disk,format=raw -m 2G -enable-kvm -net nic -net user -monitor unix:/home/herpiko/src/bift/monitor,server,nowait -serial vc -vga virtio
```