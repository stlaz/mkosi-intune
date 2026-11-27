# Intune for Linux feat. systemd-nspawn

You want to access corporate resources with
[Edge](https://www.microsoft.com/en-us/edge),
but your distro is not (yet) supported by
[Intune](https://learn.microsoft.com/en-us/mem/intune/user-help/enroll-device-linux)?
No worries, you can run Intune and Edge in
[systemd-nspawn](https://www.freedesktop.org/software/systemd/man/systemd-nspawn.html)
container :partying_face:

I created this on Debian Sid (unstable) using the latest dependencies.
It's unlikely to be compatible with your system.
This is only provided for reference and to potentially be helpful.
Please be aware that there are no warranties, so proceed with caution and review the code before running it.
If you don't understand the code, it's best not to use it.

WARNING: This may not be the compliant way of doing things.

## Dependencies

[`mkosi` v27.1 or newer](https://github.com/systemd/mkosi),
`apt`,
`bubblewrap`,
`pcscd`,
`pipewire | pulseaudio | pipewire-pulse`,
`sudo`,
`systemd-container`,
`ubuntu-keyring`,
`uidmap`,
`xorg | wayland`,
`zstd`
and something else that slipped my mind.

## Build & Install

```
git clone https://github.com/4nd3r/mkosi-intune
cd mkosi-intune
make
sudo make install
```

Run `make` as your normal desktop user so that your UID and session sockets
are used. Only installation needs root. Building the image prompts for the
container user's password.

### Wayland

The active host socket is selected using `WAYLAND_DISPLAY` and
`XDG_RUNTIME_DIR` (including absolute socket paths), then mounted at
`/run/host-wayland`. Container logins export this path as `WAYLAND_DISPLAY`,
and the Edge wrapper selects Wayland automatically. Generating the
configuration fails if `WAYLAND_DISPLAY` is unset or its socket doesn't exist,
so run `make` from within a Wayland session.

The socket must also exist when starting the container. If the compositor
changes its socket, regenerate the configuration
with `make nspawn` from the desktop session and reinstall/restart the container.

## Use

```
sudo machinectl login corphost
```

Begin by running `intune-portal` to register your machine. Once that's
complete, you can use `microsoft-edge` to take deep dive into corporate
resources. Make sure that the Edge profile status shows "*Sync is on*" before
proceeding, as things may not work properly otherwise.

When authenticating for the first time in `intune-portal` and an unknown error
occurs with hints about the *default keyring* in `journalctl --user`, restart
the container. There appears to be an issue with keyring initialization during
the first login. Occasionally, *Gnome Keyring* and *Identity Broker* do not
interact correctly immediately, necessitating a session restart.

## Networking

With `VirtualEthernet=yes` (default), the container gets its own network space.
Its `host0` interface uses DHCP through `systemd-networkd`, and
`systemd-resolved` handles DNS inside the container. `ResolvConf=off` prevents
nspawn from replacing the container's resolver symlink with host settings.
The host must provide DHCP and forwarding/NAT for the container's virtual
Ethernet link. This is done by `systemd-networkd` using its default
`80-container-ve.network` configuration, so **`systemd-networkd` must be
running on the host**:

```
sudo systemctl start systemd-networkd.service
```

The container configuration does not modify host networking.

### With NetworkManager

`systemd-networkd` only configures interfaces matched by a `.network` file, and
the default one only matches the container's `ve-*` interfaces. To keep it
from fighting with NetworkManager:

- Don't add catch-all `.network` files (for example matching `Name=*` or
  `Type=ether`) to `/etc/systemd/network/`.
- Keep NetworkManager away from the `ve-*` interfaces. Its udev rules already
  ignore most veth devices, but you can make this explicit with
  `/etc/NetworkManager/conf.d/10-unmanaged-ve.conf`:

```
[keyfile]
unmanaged-devices=interface-name:ve-*
```

Reload with `sudo nmcli general reload`.

### OpenVPN 3

The image includes `openvpn3-client`. The generated nspawn
configuration binds `/dev/net/tun`; nspawn retains `CAP_NET_ADMIN` for private
networking, allowing the client to create tunnels and configure routes. VPN
routes and DNS changes apply only inside the container, not to the host.
OpenVPN 3 is not preconfigured; to send its DNS settings to the container's
`systemd-resolved`, run this once inside the container (it needs a running
D-Bus, so it can't be done at build time):

```
sudo openvpn3-admin netcfg-service --config-set systemd-resolved 1
```

Ensure `/dev/net/tun` exists on the host before starting the container; if
necessary, load the host's module with `sudo modprobe tun`. Kernel modules
belong to the host, so don't install a DCO kernel module inside the container.

After logging into the container, import your organization's OpenVPN profile:

```
openvpn3 config-import --config ~/Downloads/corporate.ovpn --name corporate --persistent
openvpn3 session-start --config corporate
openvpn3 sessions-list
openvpn3 session-manage --config corporate --disconnect
```

To share the host network instead, edit `mkosi.output/corphost.nspawn` after
building: set `VirtualEthernet=no`, uncomment `Capability=CAP_NET_ADMIN` and
set `ResolvConf=bind-host`. This also lets
the container change host routes and potentially DNS, so isolated networking
is recommended for VPN use.

### systemd v256 or newer

Since v256, `IPForward=` is deprecated and replaced with the per-link settings.

See https://github.com/systemd/systemd/issues/33004#issuecomment-2131387501 for details.

## Smartcard

Close Edge and...

```
opensc-tool -l
modutil -dbdir sql:$HOME/.pki/nssdb -add opensc-pkcs11 -libfile /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
certutil -d sql:$HOME/.pki/nssdb -A -t CT,c,c -n YourCorporateCA -i YourCorporateCA.cer
```

**NB!** `pcscd` [2.0.1](https://github.com/LudovicRousseau/PCSC/blob/2.0.1/ChangeLog)
enabled polkit by default, which breaks reading smartcard in container for regular user.

Workaround is to allow your user in a polkit rule in host, for example in
`/etc/polkit-1/rules.d/49-pcsc-container.rules` (replace `youruser`):
```
polkit.addRule(function(action, subject) {
    if ((action.id == "org.debian.pcsc-lite.access_pcsc" ||
         action.id == "org.debian.pcsc-lite.access_card") &&
        subject.user == "youruser") {
        return polkit.Result.YES;
    }
});
```

Don't forget to restart `pcscd.service`.

The container doesn't run its own `pcscd`, it uses the host's through the bind
mounted socket. `yubikey-manager` is installed for YubiKey support, and its
`pcscd` dependency is masked in the container.

## NVIDIA

If you have NVIDIA GPU and things don't work on Xorg,
then you have to install NVIDIA drivers **inside of container**.
Something like `./nvidia-installer -e --no-kernel-modules`
should do the trick.
