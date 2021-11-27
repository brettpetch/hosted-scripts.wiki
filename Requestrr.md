A frequently asked question we get from customers is if we have support for Requestrr. At the time of writing, we don't officially support it, but it can be installed using a script a community member has written.

Requestrr is a chatbot used to simplify using services like Sonarr/Radarr/Ombi via the use of chat!

## Installation

Before installation, please consider reading the installer script. You can read it on the [GitHub Repo](https://github.com/brettpetch/hosted-scripts/blob/master/requestrr.sh). You can run the script by using the following command:

```bash
bash <(curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/requestrr.sh")
```

:::tip
If something goes wrong during your install, please consider checking the logs and the output in your console. You may find them by running the following:

```bash
less -r +G ~/.logs/requestrr.log
```

These can be helpful in cases where you need to see the output from installation.
:::

On first run, go to `http://<hostname.io>:<yourportnumber>/requestrr` to access Requestrr. This should ask you to setup some credentials. Keep in mind that this application is exposed on the public internet.

## Controlling the Systemd Service

```bash
systemctl (start|stop|restart|reload|enable|disable) --user requestrr
```

## Troubleshooting

For most troubleshooting, please consider consulting the [Requestrr Wiki](https://github.com/darkalfx/requestrr/wiki). If you had Sonarr or Radarr installed at the time of install, Requestrr will grab the client settings and import them on first run. You should only need to set them as your download clients.

#### I Can't Remember my Port Number

Run the following via SSH.

```bash
jq .Port ~/Requestrr/config/settings.json
```

#### Viewing logs

:::tip  
For application specific logs, consider running the following:

```bash
systemctl --user status requestrr
```

You can exit `less` by pressing `q` at any point.
:::
