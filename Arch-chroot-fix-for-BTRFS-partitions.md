When trying to fix my arch laptop with arch-chroot I kept running into an error when I couldn't mount sda1 . This is because I was using btrfs and not ext4 like some of the guides where suggesting.

For BTRFS use...
~~~
sudo mount /dev/sda2 /mnt -o subvol=@
sudo mount /dev/sda2 /mnt/boot/efi
sudo arch-chroot /mnt
~~~
