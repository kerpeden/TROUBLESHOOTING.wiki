blk_update_request: I/O error, dev fd0, sector 0

`sudo rmmod floppy`

`echo "blacklist floppy" | sudo tee /etc/modprobe.d/blacklist-floppy.conf`

`sudo dpkg-reconfigure initramfs-tools`