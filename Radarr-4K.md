A frequently asked question we get from customers is if we have support for Radarr 4K. At the time of writing, we don't officially support it, but it can be installed using a script a community member has written.

Radarr is a movie collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new movies and will interface with clients and indexers to grab, sort, and rename them. It can also be configured to automatically upgrade the quality of existing files in the library when a better quality format becomes available.

## Installation

Before installation, please consider reading the installer script. You can read it on the [GitHub Repo](https://github.com/brettpetch/hosted-scripts/blob/master/radarr4k.sh). You can run the script by using the following command:

```bash
bash <(curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/radarr4k.sh")
```

:::tip
If something goes wrong during your install, please consider checking the logs and the output in your console. You may find them by running the following:

```bash
less -r +G ~/.logs/radarr4k.log
```

These can be helpful in cases where you need to see the output from installation.
:::

On first run, go to `http://<hostname.io>:<yourportnumber>` to access Radarr 4K. This should ask you for credentials. Keep in mind that this application is exposed on the public internet.

## Controlling the Systemd Service

```bash
systemctl (start|stop|restart|reload|enable|disable) --user radarr4k
```

## Troubleshooting

For most troubleshooting, please consider consulting the [Radarr Docs](https://wiki.servarr.com/radarr).

#### I Can't Remember my Port Number

Run the following via SSH.

```bash
grep -oPm1 "(?<=<Port>)[^<]+" /home/$(whoami)/.config/Radarr4k/config.xml
```

#### Viewing logs

:::tip  
For application specific logs, consider running the following:

```bash
systemctl --user status radarr4k
```

You can exit `less` by pressing `q` at any point.
:::
