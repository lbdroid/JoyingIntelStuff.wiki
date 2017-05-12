# On the system layout:

Looks like the update package contains a partial disk image, fwu_image.bin
This file gets written to the unit during update.zip firmware updates (through recovery).
```
package_extract_file("fwu_image.bin", "/dev/block/platform/soc0/e0000000.noc/by-name/ImcPartID122");
```
Not sure what the next line does in the updater-script
```
intel_install_firmware_update("fwu_image.bin", "/dev/block/platform/soc0/e0000000.noc/by-name/ImcPartID122");
```
It could be no different than the package_extract_file, but before we try doing anything with these, it would probably be a good idea to RE the actual process.

Inside that file, there are a few interesting things. Bootloader, a couple of raw boot partitions, and the sofia hypervisor.

It is worth noting that just because the partition is labelled as number 122, does not mean that it is actually "after" everything smaller than 122. I suspect that this partition is actually at or very near to the BEGINNING. I also believe that those two raw boot partitions are actually the boot and recovery partitions, which makes it somewhat hilarious that just shortly before installing fwu_image.bin, they install the boot.img. It would seem (unsurprisingly), that China is installing the boot partition TWICE. They actually do a lot of things twice. Its a wonder that these devices work at all!


# On repacking bootable images:

Currently working on the process here;
https://github.com/lbdroid/JoyingIntelStuff/issues/2


# On hex editing the kernel:

Naturally, the longer they have to monkey with things, the more broken things will become. Currently, I am in the process of figuring out how to take apart the boot image, hand edit the kernel, and put it back together.

Since the mkbootimg part is now documented, the next part is the actual edit of the kernel.
We need to start with a zImage, and end up again, with a zImage.
unmkbootimg spits out the zImage in a file called "zImage". split_bootimg.pl calls it boot.img-kernel. They are the same file.

From there, we can pull out the vmlinux using the extract-vmlinux script (found in linux/scripts/).
Now we can just look up our functions with the System.map and hand edit the kernel, right? WRONG!
We need to pull out the map from a *running* system, it will be found at /proc/kallsyms. Now reading this file isn't quite as simple as just "cat /proc/kallsyms" -- that will spit out all the symbols, sure, but their addresses will all be ZERO. We need to "echo 0 > /proc/sys/kernel/kptr_restrict", then "cat /proc/kallsyms", and it will dump out the symbols, including their proper addresses within the kernel.

Now we can "objdump -D vmlinux > vmlinux.asm", figure out the changes we want to make, hexedit the vmlinux (not the asm), and then......?

Ok, because the original was a compressed zImage/vmlinuz <-- with a "z" not an "x", it means we need to put that back together into a new zImage.

So, we just "gzip -n -9 vmlinux > zImage", right? NO! This just creates a vmlinux.gz, which is no good, it isn't executable.

Here is the thing, in order for the zImage to actually boot on the machine, it needs to be able to extract itself into memory and jump there. This is normally done automatically while you're compiling the kernel, so there is no documentation anywhere regarding how to do this when you have a binary vmlinux.gz. The part that does that normally comes out of linux/arch/x86/boot/compressed/ -- but I'll have to work out a process to add a ready-made vmlinux.gz into it.

Once that is done, then we should be able to just mkbootimg it and expect it to boot.