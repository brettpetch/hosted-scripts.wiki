A frequently asked question we get from customers is if we have support for Mylar3. At the time of writing, we don't officially support it, but it can be installed using a script a community member has written.

Mylar is an automated Comic Book (cbr/cbz) downloader program for use with NZB and torrents.

Mylar allows you to create a watchlist of series that it monitors for various things (new issues, updated information, etc). It will grab, sort, and rename downloaded issues. It will also allow you to monitor weekly pull-lists for items belonging to said watchlisted series to download, as well as being able to monitor and maintain story-arcs.


## Installation

Before installation, please consider reading the installer script. You can read it on the [GitHub Repo](https://github.com/brettpetch/hosted-scripts/blob/master/mylar3.sh). You can run the script by using the following command:

```bash
bash <(curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/mylar3.sh")
```

:::tip
If something goes wrong during your install, please consider checking the logs and the output in your console. You may find them by running the following:

```bash
less -r +G $HOME/.logs/mylar.log
```

These can be helpful in cases where you need to see the output from installation.
:::

On first run, go to `http://<hostname.io>:<yourportnumber>` to access Mylar. This should be secured with your slot username and the password you entered during setup. Keep in mind that this application is exposed on the public internet.

## Controlling the Systemd Service

```bash
systemctl (start|stop|restart|reload|enable|disable) --user mylar
```

## Troubleshooting

For most troubleshooting, please consider consulting the [Mylar3 Docs](https://github.com/mylar3/mylar3#readme).

#### I Can't Remember my Port Number

Run the following via SSH.

```bash
grep "http_port" /home/$(whoami)/.config/mylar/config.ini
```

#### Viewing logs

:::tip  
For application specific logs, consider running the following:

```bash
journalctl --user -u mylar
```

You can exit `less` by pressing `q` at any point.
:::
