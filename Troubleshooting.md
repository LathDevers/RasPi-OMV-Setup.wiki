# OMV Web interface throws me out immediately after login

https://forum.openmediavault.org/index.php?thread/41619-web-interface-throws-me-out-immediately/

This is most probably caused because the OS drive is full. To find out, run:

```bash
df
```

*Source: https://forum.openmediavault.org/index.php?thread/33600-how-to-fix-full-os-filesystem-gui-login-loop/*

Find out what is taking up space with:

```bash
sudo du -xhd1
cd foldername
```

> it is most probably: `/var/lib/docker` (and you can't enter the docker folder, because of permission issue)
>
> Here is how to enter `docker` folder: https://stackoverflow.com/questions/20813486/exploring-docker-containers-file-system
>
> https://forum.openmediavault.org/index.php?thread/34342-omv-drive-keeps-filling-up/
>
> **Suspect: big log files**
> 
> `docker logs [container-name]` \
> `sudo sh -c "du -ch /var/lib/docker/containers/*/*-json.log"`
> https://stackoverflow.com/questions/42510002/docker-how-to-clear-the-logs-properly-for-a-docker-container
>
> https://serverfault.com/questions/637996/clearing-deleting-docker-logs
>
> https://blog.jongallant.com/2017/11/delete-docker-container-log-files/
>
> As far as I can see, log files take up only 1GB. This is not the problem...

## How to clean up Docker space

```bash
sudo docker system df # this will provide information
sudo docker system prune --volumes # remove unused images, stopped containers and clean up your Docker install
```

*Source: https://forum.openmediavault.org/index.php?thread/31887-cleaning-up-dockers/*

## How to move docker folder to a media disk

In **System** > **omv-extras** > **Docker**: change docker folder (from default `/var/lib/docker`) to one on a media disk (for example: `/srv/dev-disk-by-uuid-10C4B9617AABC62B/dusty/docker`, to find out the path, you can visit **Storage** > **Shared Folders**).

> ☠️ This way CPU was working 24/7 average 80%. So I moved docker back to default, and bought a bigger SD card + [**copied**](https://www.youtube.com/watch?v=yREOajrnBIM) the OS disk to the new card.

Click **Save**, and wait.

Install **Portainer** again.

*Source: https://www.youtube.com/watch?v=9h24GbK-cnA*

Remove old folder:

```bash
sudo rm -r <dirname>
# example:
$ sudo rm -r /var/lib/docker/
```

# How to transfer OS to a bigger SD card

1. Download **H2testw** and **verify** your new blank SD card with it. *(This will take some time...)*

   ![](https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/Screenshot%202022-10-27%20at%2020.50.11.png)

2. Download **Win32 Disk Imager**
   - select your old OS SD card
   - name the `.img` file
   - check `Read Only Allocated Partitions`
   - finally, click **Read**

   This will take time, again...

   - when **read** finished, click **Verify Only**

   This will take the same amount of time as reading the card.

3. Use either **Raspberry PI Imager** or **Etcher** etc. to burn the `.img` file on the new SD card

   - don`t forget to setup SSH with the same password as before

*Source: https://www.youtube.com/watch?v=yREOajrnBIM*

4. If the new SD card has bigger capacity then the old one, you need to extend the data partition.

   ```bash
   pi@raspberrypi:/ $ lsblk
   NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
   sda           8:0    0   1.8T  0 disk
   ├─sda1        8:1    0   200M  0 part
   └─sda2        8:2    0   1.8T  0 part /srv/dev-disk-by-uuid-34F5EE1202469FF7
   sdb           8:16   0   1.8T  0 disk
   ├─sdb1        8:17   0 931.5G  0 part /srv/dev-disk-by-uuid-2a24ad88-d8e0-489b-9d1f-be706f81f4b4
   └─sdb2        8:18   0 931.5G  0 part /srv/dev-disk-by-uuid-10C4B9617AABC62B
   mmcblk0     179:0    0 119.1G  0 disk
   ├─mmcblk0p1 179:1    0   256M  0 part /boot
   └─mmcblk0p2 179:2    0  14.6G  0 part /
   ```

   Start `fdisk`:

   ```bash
   sudo fdisk /dev/mmcblk0
   ```

   Use the `parted` (partition editor) tool to resize the partitions.

   ```bash
   $ sudo parted /dev/mmcblk0
    (parted) unit chs
    (parted) print
    Disk /dev/mmcblk0: 121535,3,31
    Sector size (logical/physical): 512B/512B
    BIOS cylinder,head,sector geometry: 121536,4,32.  Each cylinder is 65.5kB.
    Partition Table: msdos
 
    Number  Start      End         Type     File system     Flags
     1      16,0,0     1215,3,31   primary  fat32           lba
     2      1232,0,0   26671,3,31  primary  ext4
   ```

   ```bash
   (parted) rm 2
   (parted) mkpart primary 1232,0,0 121534,3,31
   (parted) quit
   ```

   Reboot

   ```bash
   sudo shutdown -r now
   ```

   Grow the file system

   ```bash
   sudo resize2fs /dev/mmcblk0p2
   ```

   This will take a few minutes, depending on the size and speed of your SD card.

   When it is done, you can check the new size with:

   ```bash
   df
   ```

*Source: https://elinux.org/RPi_Resize_Flash_Partitions#Manually_resizing_the_SD_card_on_Raspberry_Pi*

# Increase swap to increase memory

To check swap size:

```bash
free -m
```

1. First you need to temporarily stop swapping

   ```bash
   sudo dphys-swapfile swapoff
   ```

2. Modify the swap configuration file.

   ```bash
   sudo nano /etc/dphys-swapfile
   ```

   Navigate to this line:

   ```bash
   CONF_SWAPSIZE=100 # this is in MiB
   ```

   Change the numerical value. (for example 1 GiB = 1024 MiB --> `CONF_SWAPSIZE=1024`)

   Save the file by pressing `CTRL` + `X`, then `Y`, then `ENTER`

3. Re-initialize swap file:

   ```bash
   sudo dphys-swapfile setup
   ```

4. Turn on swapping

   ```bash
   sudo dphys-swapfile swapon
   ```

5. Restart the RasPi

   ```bash
   sudo reboot
   ```

*Source: https://forums.raspberrypi.com/viewtopic.php?t=246029*

*Source: https://pimylifeup.com/raspberry-pi-swap-file/*