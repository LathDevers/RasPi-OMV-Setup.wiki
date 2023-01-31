# Skip Intro

[**GitHub Repository**](https://github.com/ConfusedPolarBear/intro-skipper)

1. On Jellyfin interface (192.168.x.x:8096) go to hamburger menu and **Dashboard**

2. Go to **Plugins** at the bottom, then **Repositories** tab at the top

3. Click the `+` sign at Repositories

   - Repository Name: anything, e. g. `Skip Intro`
   - Repository URL: `https://raw.githubusercontent.com/ConfusedPolarBear/intro-skipper/master/manifest.json`
   - click **Save**

4. Under **Catalog** click the newly added `Intro Skipper` plugin and click Install (select the newest version)

5. Reboot the Pi (or if you can, just Jellyfin)

   ```bash
   sudo reboot
   ```

6. Then in the menu at the bottom, click **Scheduled Tasks** and click the `play` button at **Detect Introductions** task

   - this may take a while, depending on the size of your media library (in my case, it was a couple of hours)