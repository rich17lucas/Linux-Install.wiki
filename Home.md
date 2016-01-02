Welcome to the Linux-Install wiki!

### To be able to ping Windows by Name:
```
sudo apt-get install windbind
sudo apt-get install libnss-winbind
sudo vim /etc/nsswitch and append 'wins' after 'files'
```
1. Edit `/etc/samba/smb.conf` & update the 'Workgroup' name (default is Workgroup).

2. Add `Client Max Protocol = SMB2` to the [Global] section of your smb.conf -- note that the `max protocol = SMB2` only affects the server, not the client, so it needs the specific option "Client Max Protocol". (`sudo gedit /etc/samba/smb.conf`)  << _not sure if this is required_

3. Restart your smbd and nmbd (`sudo service nmbd restart` -- same command for smbd)  << _not sure if this is required._

###Installing Spotify
Follow the instructions at https://www.spotify.com/uk/download/linux/
Install libgcrypt11 (https://launchpad.net/ubuntu/+archive/primary/+files/libgcrypt11_1.5.3-2ubuntu4.2_amd64.deb)

###Installing SSH
Install 'Secure shell client and server (metapackage)' from the Software Center

