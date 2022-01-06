***

***

***


# Due to a vulnerability that has been uncovered, please do not use this script for the time being!



***

***

***


A frequently asked question we get from customers is if we have support for Autobrr. At the time of writing, we don't officially support it, but it can be installed using a script a community member has written.

Autobrr monitors IRC announce channels to get releases as soon as they are available with good filtering. Built on Go/React to be resource friendly. A modern single binary replacement for autodl-irssi+rutorrent plugin.

## Installation

Before installation, please consider reading the installer script. You can read it on the [GitHub Repo](https://github.com/brettpetch/hosted-scripts/blob/master/autobrr.sh). You can run the script by using the following command:

```bash
bash <(curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/autobrr.sh")
```

:::tip
If something goes wrong during your install, please consider checking the logs and the output in your console. You may find them by running the following:

```bash
less -r +G ~/.logs/autobrr.log
```

These can be helpful in cases where you need to see the output from installation.
:::

On first run, go to `http://<hostname.io>:<yourportnumber>` to access autobrr. This should be secured with your slot username and the password you entered during setup. Keep in mind that this application is exposed on the public internet.

## Controlling the Systemd Service

```bash
systemctl (start|stop|restart|reload|enable|disable) --user autobrr
```

## Troubleshooting

For most troubleshooting, please consider consulting the [Autobrr Docs](https://autobrr.com/).

#### I Can't Remember my Port Number

Run the following via SSH.

```bash
grep "port" /home/$(whoami)/.config/autobrr/config.toml
```

#### Viewing logs

:::tip  
For application specific logs, consider running the following:

```bash
journalctl --user -u autobrr
```

You can exit `less` by pressing `q` at any point.
:::
