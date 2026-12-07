# VPN (if you're off campus)

From outside DTU, the HPC doesn't accept your password alone, so you need the VPN **once** to register your SSH key. After that, no more VPN.

## 1. Install VPN client

```bash
brew install openconnect
```

Otherwise there *seems* to be a [Cisco AnyConnect client](https://net.ait.dtu.dk/vpn/) that you can use instead.

## 2. Connect to DTU VPN

```bash
sudo openconnect --protocol=anyconnect --user=sXXXXXX vpn.dtu.dk
```

Provide your DTU password when requested.

You're connected when it prints a list of `add net ...` routes and `Send CSTP Keepalive`.

> If it stays stuck at `POST https://vpn.dtu.dk/`, your network is probably blocking it. Try a phone hotspot.

## 3. Go back to the main setup

Keep this terminal window open (to stay connected to the VPN), open a new one and follow the [main setup](README.md#the-dumb-safe-first-setup) from step 1.
