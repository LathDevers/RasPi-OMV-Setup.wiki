<p align="center">
   <a href="https://github.com/jellyfin/jellyfin/releases">
      <img alt="Jellyfin" src="https://img.shields.io/github/release/jellyfin/jellyfin.svg?label=Jellyfin"/>
   </a>
   <a href="https://github.com/jellyfin/jellyfin-android/releases">
      <img alt="Jellyfin Android" src="https://img.shields.io/github/release/jellyfin/jellyfin-android.svg?label=Jellyfin%20Android"/>
   </a>
   <a href="https://github.com/jellyfin/jellyfin-expo/releases">
      <img alt="Jellyfin iOS" src="https://img.shields.io/github/release/jellyfin/jellyfin-expo.svg?label=Jellyfin%20iOS"/>
   </a>
   <a href="https://github.com/jellyfin/Swiftfin/releases">
      <img alt="Swiftfin" src="https://img.shields.io/github/release/jellyfin/Swiftfin?label=Swiftfin"/>
   </a>
   <a href="https://github.com/jellyfin/jarnedemeulemeester/findroid/releases">
      <img alt="Findroid" src="https://img.shields.io/github/release/jarnedemeulemeester/findroid.svg?label=Findroid"/>
   </a>
</p>

<p align="center">
<img src="https://play-lh.googleusercontent.com/SCsUK3hCCRqkJbmLDctNYCfehLxsS4ggD1ZPHIFrrAN1Tn9yhjmGMPep2D9lMaaa9eQi"/>
</p>

# Installation of [**Jellyfin**](https://jellyfin.org) with OMV-Extras

Find source [**here**](https://www.youtube.com/watch?v=c28kUNKJcqQ).

1. Install OMV-Extras

   - ssh into RasPi with user that is in `sudo` group
   - write `sudo su` to get root privileges
     ```bash
     sudo su
     ```
   - install omv-extras with
     ```
     wget -O - https://github.com/OpenMediaVault-Plugin-Developers/packages/raw/master/install | bash
     ```

2. Find **omv-extras** menu under **System** in the OMV GUI

3. Select **Portainer** and **Install** it.

4. Select **Open Web** or go to `http://192.168.x.x:9000`

5. Create a user account

6. Select **Get Started**

7. Select **local**

Now we install **Jellyfin** in the docker

1. Select **Volumes**, then **Add Volume** &rarr name it **Jellyfin**, click **Create the Volume**

2. Select **Containers**, then **Add Container** &rarr name it **Jellyfin**, enter **Image**: `linuxserver/jellyfin`

3. Click `publish a new network port` 3 times

   | host | container | protocol | comment |
   | :---: | :---: | :---: | :---: |
   | 8096 | 8096 | TCP | |
   | 7359 | 7359 | UDP | |
   | 1900 | 1900 | UDP | optional |

4. At the bottom, under **Advanced container settings**, select **Volumes** (instead of **Command & logging**)

   - in either OMV GUI > **Storage** > **Shared Folders**, or in a Terminal, check for media path (it should look something like this: `/srv/dev-disk-by-uuid-34F5EE1202469FF7/nasty/Movies`)
   - map additional volume
     - container: `/config` - Volume\
       volume: `Jellyfin - local`
   - map additional volume
     - container: `/data/movies` - Bind\
       volume: `/srv/dev-disk-by-uuid-34F5EE1202469FF7/nasty/Movies` - Read-only
   - map additional volume
     - container: `/data/shows` - Bind\
       volume: `/srv/dev-disk-by-uuid-34F5EE1202469FF7/nasty/TV Shows` - Read-only (just simply write space between TV and Shows in the path)

5. Under **Env** click `add environment variables`

   | name | value |
   | :---: | :---: |
   | PUID | 1000 |
   | PGID | 1000 |
   | TZ | Europe/Berlin |

6. Change **Restart policy** to **Unless Stopped**

7. Finally, **Deploy the container**.

In the browser, go to `192.168.x.x:8096`

1. Select language

2. Create username and password

3. Setup libraries

   - Click `Add Media Library`
   - Select type (`Movies` or `Shows`)
   - Type Display name (`Movies` or `TV Shows`)
   - Click the `+` sign right to Folders and select the appropriate bind (`/data/movies` or `/data/shows`)

4. The rest you can just click through and you're done

# Update Portainer

Simply go to OMV GUI, System > omv-extras and click Portainer and click **Install**.

<p align="center">
   <img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/SCR-20230423-txpx.png" width="700"/
</p>

OMV will redeploy Portainer with the newest version.

# Update Jellyfin Server

<a href="https://github.com/jellyfin/jellyfin/releases">
   <img alt="Jellyfin" src="https://img.shields.io/github/release/jellyfin/jellyfin.svg?label=Jellyfin"/>
</a>

1. In Portainer (`192.168.x.x:9000`) go to **Containers**

2. Click the name of the server (i. e. Jellfin, blue and underlined)

   <p align="center">
      <img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/Screenshot%202023-04-23%20at%2022.30.47.png" width="950"/>
   </p>

3. At **Actions**, click **Recreate**

   <p align="center">
      <img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/Screenshot%202023-04-23%20at%2022.30.57.png" width="950"/>
   </p>

4. Switch the **pull latest image** toggle ON

   <p align="center">
      <img src="https://github.com/LathDevers/RasPi-OMV-Setup/blob/master/SCR-20230423-tluf.png" width="450"/>
   </p>

5. Wait until recreate is done