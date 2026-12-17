# Getting started

This page takes you from nothing to hearing an AES67 device and sending it a tone. It follows the repository's own first-hour guide, which says it has not yet been tried by someone using only that page. The same is true of this wiki page, so expect rough edges. Tell us where it fails.

## What you need

- A computer with a wired network port (built in, or a USB adapter). Wi-Fi is not enough for sending, or for following PTP. (Listening over Wi-Fi is possible: see [Receive a stream](Receive-a-stream).)
- A network switch that the computer and the device both plug into.
- One AES67 device. The one the project was written against is a Dante device with AES67 mode turned on in Dante Controller, **and restarted afterwards**. Turning it on and not restarting leaves it silent.
- If the switch is managed and has an AES67 or pro-AV profile, turn it on. See [Troubleshooting](Troubleshooting).

## Install

1. Install Rust 1.88 or later with rustup.
2. Install what the sound code needs to build.
   - Fedora: `sudo dnf install gcc alsa-lib-devel`
   - Debian, Ubuntu, Raspberry Pi OS: `sudo apt install build-essential libasound2-dev`
   - macOS: `xcode-select --install`
3. Install the command. Pre-releases must be named:

```
cargo install paradiso-cli@0.1.0-beta.2
```

The first install takes minutes, because it downloads the crates and the crates.io index. The program is `~/.cargo/bin/paradiso`.

Or build it from a clone:

```
git clone https://github.com/TheChaseFiore/paradiso && cd paradiso
cargo build --release -p paradiso-cli
```

The program is then `target/release/paradiso`.

Check it runs with `paradiso --help`.

## Linux: permission and firewall

PTP uses UDP ports 319 and 320, which Linux keeps for root. `send` also wants real-time scheduling. Give the program both, in one command:

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep ~/.cargo/bin/paradiso
```

Repeat this after every reinstall or rebuild. A second `setcap` replaces the first, so always give both in one line.

If the machine has a firewall, allow PTP and IGMP:

```
sudo firewall-cmd --add-port=319-320/udp
sudo firewall-cmd --add-protocol=igmp
```

Without IGMP, the stream stops after about a minute. These settings last until the firewall reloads or the machine restarts. A stricter firewall zone needs more ports: see [Troubleshooting](Troubleshooting).

macOS needs neither step.

## Find your interface

```
paradiso interfaces
```

Each line shows a name, an address and the link kind: `wired`, `wifi` or `unknown`. Pick the wired one. This wiki writes its address as `192.0.2.10`; use yours. If you leave `--interface` out, Paradiso takes the first interface with an IPv4 address, which may be the wrong one on a laptop. Name it every time.

## See streams

```
paradiso discover --interface 192.0.2.10
```

It listens for up to 35 seconds and prints one line per stream. Wait for the whole time: devices repeat their announcements about every 30 seconds. A Dante device only announces a stream once a multicast flow exists for it, so make one in Dante Controller first.

## Listen

```
paradiso receive "NAME" --interface 192.0.2.10 --no-serve --play
```

`NAME` is part of the name that `discover` printed. If it fits more than one stream, Paradiso lists them and stops: use more of the name. The audio plays on the default sound output. Stop with Ctrl-C.

Once a second, a status line is printed. Read it like this:

- `PTP locked` is what you want. `PTP unlocked` means the clock has not locked yet, which takes a few seconds.
- `pkt/s` is 1000 for 1 ms packets. 0 means the stream stopped.
- `lost` should stay at 0 on a wired link.
- `late` should stay at 0. If it climbs, the network is delaying audio.
- `peak` is the loudest sample in the last second.

## Send a tone

```
paradiso send --interface 192.0.2.10 --name "My Tone" --no-serve --tone 440 --level -20 --channels 2
```

This announces a stream called "My Tone" and sends a 440 Hz sine at -20 dBFS on two channels, as L24 at 48 kHz with 1 ms packets. In Dante Controller it appears as an AES67 transmitter. Subscribe a receiving channel of your device to it. Lower the volume first.

## What `--no-serve` means

PTP is the network's clock. Normally a device is the clock and Paradiso only follows it. With `--no-serve`, Paradiso never offers time. Leave it off only when no other PTP clock is on the network: then Paradiso serves time as a clock of last resort, on a wired link. See [PTP basics and domains](PTP-basics-and-domains).

## Next

- [Receive a stream](Receive-a-stream), [Send a stream](Send-a-stream)
- Something wrong? [Troubleshooting](Troubleshooting)

Draws on: [docs/first-hour.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/first-hour.md), [README.md](https://github.com/TheChaseFiore/paradiso/blob/main/README.md), [docs/TROUBLESHOOTING.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/TROUBLESHOOTING.md).
