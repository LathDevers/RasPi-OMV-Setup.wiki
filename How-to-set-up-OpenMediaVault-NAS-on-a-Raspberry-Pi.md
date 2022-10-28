![](https://cdn.pimylifeup.com/wp-content/uploads/2020/04/Raspberry-Pi-OpenMediaVault-Thumbnail.jpg)

Follow the instructions in this somewhat complete [**tutorial**](https://www.youtube.com/watch?v=gyMpI8csWis&t=362s).

1. With [**Raspberry Pi Imager**](https://www.raspberrypi.com/software/) install `Raspberry PI OS Lite (64-bit)` on a Micro SD card.
   - during installation you have the option to **enable SSH** connection and set `username` (for example simply *pi*) and `password`.
2. After installation insert SD card and connect Raspberry Pi through ethernet cable to the **network** and to the **power supply**.
3. On the WiFi router site, find the Raspberry's IP address
4. On a computer type in a terminal:
    ```bash
    ssh <username>@<ip-address>
    # for example: ssh pi@192.168.1.133
    ```

    > ⛔️ If you get this error:
    > ```
    > @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    > @    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
    > @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    > IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
    > Someone could be eavesdropping on you right now (man-in-the-middle attack)!
    > It is also possible that a host key has just been changed.
    > The fingerprint for the ED25519 key sent by the remote host is
    > SHA256:Uc1PbMCNe1mWIbazhAqKf9TDYidSL12eVsMuVWa41As.
    > Please contact your system administrator.
    > Add correct host key in /Users/jozseflurvig/.ssh/known_hosts to get rid of this message.
    > Offending ED25519 key in /Users/jozseflurvig/.ssh/known_hosts:7
    > Host key for 192.168.1.133 has changed and you have requested strict checking.
    > Host key verification failed.
    > ```
    > 
    > Just type:
    > 
    > ```bash
    > ssh-keygen -R <ip-address>
    > ```

5. Update Raspberry OS

    ```bash
    sudo apt update && sudo apt upgrade
    ```

6. Install NAS OS `OpenMediaVault`
   - this will take long, and ssh connection will be lost + raspberry will get a new IP address
   - look up the new address on the router and connect to the raspberry again through ssh

   ```bash
   sudo wget -O - https://raw.githubusercontent.com/OpenMediaVault-Plugin-Developers/installScript/master/install | sudo bash
   ```

7. In a web browser, type in the new IP address
   - default `username`: *admin*
   - default `password`: *openmediavault*

8. Change password
   - in the current version it's in the upper right corner. A person icon: **User Settings** > **Change password**

9. Connect HDD via USB
   - it should now appear under **Storage** > **Disks**
   - go to **Storage** > **File Systems**, then hit `+` and **Mount**. Hit **Apply** in the upper right corner.
   - Wait until done.
   - Then under **Storage** > **Shared Folders** hit `+`, name the folder, select previously created file system, and click **Save**

10. Set access services
    - **SMB** is default for Windows (works with Mac - also Time Machine; but **SMB** is a bit faster on Windows)
    - **NFS** is for Linux/Mac
    - **AFP** is for Mac *(tried it, **SMB** is faster)*

    enable **SMB VFS**?

> 🧐 Use **CMS** NAS drives, ***not*** **SMR**!

## How to enable AFP on OMV

**AFP** is the native file and printer sharing protocol for Macs and it supports many unique Mac attributes that are not supported by other protocols. So for the best performance, and 100% compatibility, **AFP** should be used. *([**Source**](https://www.helios.de/web/EN/news/AFP_vs_SMB-NFS.html))*

First install **netatalk**:

```bash
sudo apt install netatalk
nano /etc/netatalk/afp.conf
```

Paste this into the config file:

```conf
;
; Netatalk 3.x configuration file
;

[Global]
; Global server settings

; [Homes]
; basedir regex = /home

[dusty]
path = /srv/dev-disk-by-uuid-10C4B9617AABC62B/dusty

[backup]
path = /srv/dev-disk-by-uuid-2a24ad88-d8e0-489b-9d1f-be706f81f4b4/backup
time machine = yes
```

*Source: https://forum.openmediavault.org/index.php?thread/43750-afp-on-omv-6/*

Restart **netatalk**:

```bash
sudo systemctl restart netatalk
```

*Source: https://chicagodist.com/blogs/news/using-netatalk-to-share-files-between-a-raspberry-pi-and-mac*

|| <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Apple_logo_grey.svg/1724px-Apple_logo_grey.svg.png" height="50" /> | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Windows_logo_-_2021.svg/768px-Windows_logo_-_2021.svg.png" height="45" /> |
|:---:|:---:|:---:|
|**SMB**|<img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/Screenshot%202022-10-26%20at%2022.07.52.png" height="250" />|<img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/Screenshot%202022-10-27%20at%2013.50.46.png" height="200" />|
|**AFP**|<img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/Screenshot%202022-10-28%20at%2010.03.51.png" height="250" />||

# [**How-To Install Wireguard (VPN) in docker**](https://forum.openmediavault.org/index.php?thread/40438-how-to-install-wireguard-vpn-in-docker-server-mode/)

# Create partition on Linux

```bash
sudo parted /dev/sdb
mkpart primary ext4 0% 50%
mkpart primary ntfs 50% 100%
sudo mkfs.ext4 /dev/sdb1
sudo mkntfs -f /dev/sdb2
```

> ⚠️ The `parted mkpart` command does <u>not</u> make file system, even if you specify `ext4` and `ntfs` or other in the same line! Don't let it fool you!

### Useful commands

```bash
lsblk # prints disks
sudo fdisk -l /dev/sdb # prints start-end sectors for partitions
```

### Useful links

https://linuxhint.com/parted_linux/ \
http://woshub.com/parted-create-manage-disk-partitions-linux/ \
https://www.sciencedirect.com/topics/computer-science/primary-partition

# This is how to update Linux packages

```bash
sudo apt update && sudo apt upgrade
sudo apt autoremove
```

---

\>> *Check out how you can set up [Plex Media Server](Installation-of-Plex-Media-Server) on your Raspberry Pi with OMV*