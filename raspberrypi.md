Raspberry PI UEFI firmware: https://github.com/pftf/RPi4/releases/download/v1.34/RPi4_UEFI_Firmware_v1.34.zip

### Mac Raspberry Pi Disk Build
On Mac, first find the disk to write to:
```
diskutil list 
```
e.g. output for a SD card on disk8
```
/dev/disk8 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:                            NO NAME                *31.0 GB    disk8
```

Then perform a build of osmium:
```
./build.sh
```

Then copy the Raspberry Pi firmware into the Osmium disk image:
(if you don't have mtools, install them with brew - brew install mtools)
```
./raspberry-pi-disk.sh 
```

Next unmount (eject) the SD card otherwise it will appear as busy.

Finally, overwrite the SD card contents using DD:
```
sudo umount /dev/disk8
sudo dd if=build/osmium.img of=/dev/disk8
diskutil eject /dev/disk8
```
