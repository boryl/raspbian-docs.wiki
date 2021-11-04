MacOS terminal commands:

## RESTORE SD FROM BACKUP ##

Format new card: https://www.sdcard.org/downloads/formatter/

`df -h`

`sudo diskutil unmount /dev/disk2s1`

`sudo gzip -dc ~/raspbian-image.img  | sudo dd bs=1m of=/dev/rdisk2`

`sudo diskutil eject /dev/rdisk2`

***

Change disk2s1 and rdisk2 based on the `df -h` result

***

## BACKUP A WORKING CARD ##
`df -h`

`sudo diskutil unmount /dev/disk2s1`

`sudo dd if=/dev/disk2 bs=1m | gzip > ~/sd-card-image.img.gz`

`sudo diskutil eject /dev/rdisk2`

***

Change disk2s1 and rdisk2 based on the `df -h` result

***

Source: http://blog.smalleycreative.com/linux/setup-a-headless-raspberry-pi-with-raspbian-jessie-on-os-x/