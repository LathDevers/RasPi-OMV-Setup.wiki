![](https://m.media-amazon.com/images/I/91oP1PxcmcL.png)

# Installation of Plex Media Server with docker-compose

Find source [**here**](https://forum.openmediavault.org/index.php?thread/28685-how-to-install-plex-media-server-pms-container-using-omv-and-docker-compose/).

# Installation of Plex Media Server with OMV-Extras

Finde source [**here**](https://www.wundertech.net/how-to-install-plex-on-openmediavault/).

1. Install OMV-Extras under **Plugins**

2. Find **omv-extras** menu under **System** in the OMV GUI

3. Select **Docker** and **Install** it.

   - change docker folder (from default `/var/lib/docker`) to one on a media disk *(for more, see **OMV Web interface throws me out immediately after login** section in this documenation)*
   - ☠️ This however caused the CPU to work ~80% 24/7, so moved the folder back and bought a bigger SD card + [**copied**](https://www.youtube.com/watch?v=yREOajrnBIM) the OS disk to the new card.

4. After **Docker** is installed, select **Portainer** and **Install** it.

5. Select **Open Web**

6. Create a user account

7. Select **Get Started**

8. Select **local**

Now we install **Plex** in the docker

1. Select **Volumes**, then **Add Volume** &rarr name it **Plex**, click **Create the Volume**

2. Select **Containers**, then **Add Container** &rarr name it **Plex**, enter **Image**: `linuxserver/plex:latest`

3. At the bottom, under **Advanced container settings**, select **Volumes** (instead of **Command & logging**)

   - in either OMV GUI > **Storage** > **Shared Folders**, or in a Terminal, check for media path (it should look something like this: `/srv/dev-disk-by-uuid-34F5EE1202469FF7/nasty/Movies`)
   - map additional volume
     - container: `/config` - Volume\
       volume: `Plex - local`
   - map additional volume
     - container: `/movies` - Bind\
       volume: `/srv/dev-disk-by-uuid-34F5EE1202469FF7/nasty/Movies` - Read-only
   - map additional volume
     - container: `/shows` - Bind\
       volume: `/srv/dev-disk-by-uuid-34F5EE1202469FF7/nasty/TV Shows` - Read-only (you just simply write space)

4. Under **Network** select **host**

5. Change **Restart policy** to **Always**

6. Under **Runtime & Resources** turn on **Privileged mode**

7. Finally, **Deploy the container**.

In the browser, go to `OMV_IP:32400/web/index.html`

1. Sign in.

2. Go through Plex media setup.

To update Plex Media Server: ?

---

\>> *On the next page I wrote the [solution to some problems](troubleshooting) I had to face during setup*