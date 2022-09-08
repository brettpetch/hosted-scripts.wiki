A frequently asked question we get from customers is if we have support for Prowlarr. At the time of writing, we don't officially support it, but it can be installed using a script a community member has written.

Prowlarr is a indexer manager/proxy built on the popular arr .net/reactjs base stack to integrate with your various PVR apps. Prowlarr supports both Torrent Trackers and Usenet Indexers. It integrates seamlessly with Sonarr, Radarr, Lidarr, and Readarr offering complete management of your indexers with no per app Indexer setup required (we do it all).

## Installation

Before installation, please consider reading the installer script. You can read it on the [GitHub Repo](https://github.com/brettpetch/hosted-scripts/blob/master/prowlarr.sh). You can run the script by using the following command:

```bash
bash <(curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/prowlarr.sh")
```


:::tip
If something goes wrong during your install, please consider checking the logs and the output in your console. You may find them by running the following:

```bash
less -r +G ~/.logs/prowlarr.log
```

These can be helpful in cases where you need to see the output from installation.
:::

On first run, go to `http://<hostname.io>:<yourportnumber>` to access Prowlarr. This should ask you to setup some credentials. Keep in mind that this application is exposed on the public internet.

### Setting up with other Arrs

#### Sonarr

To setup with Sonarr, you'll first need to get your bind address, which you can do by going to `http://<hostname.io>/sonarr`, logging in, then select "Settings -> General" in your sidebar, then click "Show Advanced" in the top left corner. A bind address field will appear. Copy this number (mine is `10.100.1.254`), then see the screenshot below as to how you should go about getting it running in prowlarr. Note that your ports will be different from those in the screenshot.

![Sonarr](https://i.imgur.com/gAMQAgx.png)

#### Radarr

To setup with Radarr, you'll first need to get your bind address, which you can do by going to `http://<hostname.io>/radarr`, logging in, then select "Settings -> General" in your sidebar, then click "Show Advanced" in the top left corner. A bind address field will appear. Copy this number (mine is `10.100.1.254`), then see the screenshot below as to how you should go about getting it running in prowlarr. Note that your ports will be different from those in the screenshot. Exact same setup as sonarr, I won't be adding an image here.

## Controlling the Systemd Service

```bash
systemctl (start|stop|restart|reload|enable|disable) --user prowlarr
```

## Troubleshooting

For most troubleshooting, please consider consulting the [Prowlarr Docs](https://wiki.servarr.com/prowlarr).

#### I Can't Remember my Port Number

Run the following via SSH.

```bash
grep -oPm1 "(?<=<Port>)[^<]+" /home/$(whoami)/.config/prowlarr/config.xml
```

#### Viewing logs

:::tip  
For application specific logs, consider running the following:

```bash
systemctl --user status prowlarr
```

You can exit `less` by pressing `q` at any point.
:::
