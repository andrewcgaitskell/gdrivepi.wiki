Started with Raspian Lite

https://www.raspberrypi.org/downloads/noobs/

Successfully mounted 4Tb Storage device using

https://www.raspberrypi.org/documentation/configuration/external-storage.md

Installed rclone

Config worked : spelt remote wrong a number of times

https://rclone.org/remote_setup/

good video showing upload of single file https://www.youtube.com/watch?v=uI7OdUXhREI

https://rclone.org/drive/

Then had to install raspberrypi-ui-mods as rclone needed to authorise

Tried https://rclone.org/commands/rclone_authorize/

Then had to install Synaptic and then Chromium for rclone to get authorisation

successfully got rclone sync to work - adding the -P flag gave useful feedback on progress of sync

https://rclone.org/commands/rclone_sync/

https://linoxide.com/file-system/configure-rclone-linux-sync-cloud/

uncertain whether sudo is required when running rclone 

Now want to setup the drive so it can be seen by all my devices.

Getting errors with setting up nfs

running the following : sudo update-rc.d nfs-common enable 

gave : Failed to enable unit: Unit file /lib/systemd/system/nfs-common.service is masked.

I am going to start again with a full Raspian install

The following looks like a good guide to setting up and connecting to an nfs server - it will be the firs thing I do when new pi is built

https://pimylifeup.com/raspberry-pi-nfs/

===============================================================
started again with full raspian install

it automatically mounted drive

https://www.raspberrypi.org/documentation/configuration/external-storage.md

formally going to mount drive following the above

sudo apt install exfat-fuse

sudo apt install ntfs-3g

above was already installed

unable to mount drive as it says Mount is denied because the NTFS volume is already exclusively opened

had to umount automatic mount before mounting to chosen mount

UUID=F87C7C237C7BDAB8 /mnt/gdrive FSTYPE defaults,auto,users,rw,nofail,umask=000 0 0

sudo nano /etc/fstab

To unmount either the following or shutdown pi

sudo umount /mnt/gdrive

it failed! needed to change fstype to ntfs

UUID=F87C7C237C7BDAB8 /mnt/gdrive ntfs defaults,auto,users,rw,nofail,umask=000 0 0

decided to go with samba

sudo apt-get install samba

sudo apt-get samba-common-bin

above already up to date

start sync

rclone sync /mnt/gdrive gdrive:gdrive -P

============================

lost the chain a bit

now installing postgrs

https://opensource.com/article/17/10/set-postgres-database-your-raspberry-pi


