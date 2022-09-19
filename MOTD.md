## HostingBy.Design MOTD Addition

### Example
```plaintext
         .:.:.:.
      -:::.   .:::-        Welcome back, username! 
  .::::-:::.      -:::.    Hostname: app01.lw.seedbox.io 
  o.      .:.:::- .::/o    CPU Usage: 7.79% 
  +.         .:.++:.  +    RAM Usage: 106 GiB / 251 GiB 
  +.   ...+::.        +    Quota Used: 323G / 1863G 
  o/::: .::.:.:...   .+    Bandwidth: 98.127G / 8.000T 
  .:::-        :::-:::.    Processes: 21 
      -:::.   .::/-        Uptime: 171 days 
         .:.:.:.
```

### Installation

```bash
# Download the motd.sh file
curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/motd/.hostingby.design.sh" -o $HOME/.motd.sh
# Give motd permissions to execute
chmod +x $HOME/.motd.sh
# Add to ~/.profile
cat << EOF >> $HOME/.profile
if [ -x "\$HOME/.motd.sh" ]; then
    "\$HOME/.motd.sh"
fi
EOF

. $HOME/.profile
touch $HOME/.hushlogin
```

## Swizzin.net MOTD Addition

### Example

```plaintext
  :^: ...   :^. ...
  .^^:.:^^  .^^:.:~^     Welcome back, username! 
   ^:  :^.  .~:  :^.     Hostname: xl01.lw.swizzin.ltd 
  :^. .^^..:.:. .^^..    CPU Usage: 8.82% 
       .^^.      :^^.    RAM Usage: 107 GiB / 251 GiB 
     .:.^^     ::.^^     Quota Used: 323G / 1863G 
   .^.  ^^   .^.  ^:     Bandwidth: 98.090G / 8.000T 
  .~   .~:  :^   .~.     Processes: 21 
  .~. .^:   .^. .^:      Uptime: 171 days 
   .^^^.     .^^^.
```

### Install

```bash
# Download the motd.sh file
curl -sL "https://github.com/brettpetch/hosted-scripts/raw/master/motd/.swizzin.net.sh" -o $HOME/.motd.sh
# Give motd permissions to execute
chmod +x $HOME/.motd.sh
# Add to ~/.profile
cat << EOF >> $HOME/.profile
if [ -x "\$HOME/.motd.sh" ]; then
    "\$HOME/.motd.sh"
fi
EOF

. $HOME/.profile
touch $HOME/.hushlogin
```

