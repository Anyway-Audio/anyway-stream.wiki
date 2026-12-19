# Getting started

This page takes you from nothing to hearing an AES67 device and sending it a tone. It follows the repository's own [first-hour guide](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/first-hour.md), which says it has not yet been tried by someone using only that page. The same is true of this wiki page, so expect rough edges. Tell us where it fails.

## What you need

- A computer with a wired network port (built in, or a USB adapter). Wi-Fi is not enough for sending, or for following PTP. (Listening over Wi-Fi is possible: see [Receive a stream](Receive-a-stream).)
- A network switch that the computer and the device both plug into.
- One AES67 device. The one the project was written against is a Dante device with AES67 mode turned on in Dante Controller, **and restarted afterwards**. Turning it on and not restarting leaves it silent.
- If the switch is managed and has an AES67 or pro-AV profile, turn it on. See [Troubleshooting](Troubleshooting).

## Install

**A prebuilt binary** (Linux on x86-64 and arm64, macOS on Apple silicon), no Rust needed. The script picks the right archive, checks it against the release's `SHA256SUMS`, and installs `anyway` into `~/.local/bin`. It never runs `sudo`:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-stream/main/scripts/install.sh -o install.sh
less install.sh      # read it first
sh install.sh
```

The Mac binary is not notarized yet: installed by the script it runs as it is, but a copy fetched with a browser is stopped by Gatekeeper. A Windows `.zip` is on the release page too, but Windows is **not supported yet**.

**Or from crates.io**, with Rust 1.88 or later and what the sound code needs to build:

- Fedora: `sudo dnf install gcc alsa-lib-devel`
- Debian, Ubuntu, Raspberry Pi OS: `sudo apt install build-essential libasound2-dev`
- macOS: `xcode-select --install`

Pre-releases must be named:

```
cargo install anyway-cli@0.1.0-beta.4
```

The first install takes minutes, because it downloads the crates and the crates.io index. The program is `~/.cargo/bin/anyway`.

**Or build it from a clone:**

```
git clone https://github.com/Anyway-Audio/anyway-stream && cd anyway-stream
cargo build --release -p anyway-cli
```

The program is then `target/release/anyway`. Every way to install, and what each leaves out (the binaries have no PipeWire sound card, for one): [docs/install.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/install.md).

Check it runs with `anyway --help`.

## Linux: permission and firewall

PTP uses UDP ports 319 and 320, which Linux keeps for root. `send` also wants real-time scheduling. Give the program both, in one command, naming where it was installed (`~/.local/bin/anyway` from the script, `~/.cargo/bin/anyway` from cargo):

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep ~/.local/bin/anyway
```

Repeat this after every reinstall or rebuild. A second `setcap` replaces the first, so always give both in one line.

If the machine has a firewall, allow PTP and IGMP:

```
sudo firewall-cmd --add-port=319-320/udp
sudo firewall-cmd --add-protocol=igmp
```

Without IGMP, the stream stops after about a minute. These settings last until the firewall reloads or the machine restarts. A stricter firewall zone needs more ports: see [Troubleshooting](Troubleshooting).

macOS needs neither step.

## Check the machine and the network

```
anyway doctor --interface 192.0.2.10
```

`anyway doctor` (0.1.0-beta.4 and later) listens for 5 seconds and prints one line per check (`OK`, `WARN`, `FAIL` or `SKIP`), each with a one-line fix: wired or Wi-Fi, link speed, Energy-Efficient Ethernet, multicast, PTP clocks on every domain, and more. It sends no PTP and changes no setting. `--long` listens 130 seconds, long enough to hear an IGMP querier (run it with `sudo` for that check). Paste its output into a report.

## Find your interface

```
anyway interfaces
```

Each line shows a name, an address and the link kind: `wired`, `wifi` or `unknown`. Pick the wired one. This wiki writes its address as `192.0.2.10`; use yours. If you leave `--interface` out, Anyway Stream takes the first interface with an IPv4 address, which may be the wrong one on a laptop. Name it every time.

## See streams

```
anyway discover --interface 192.0.2.10
```

It listens for up to 35 seconds and prints one line per stream. Wait for the whole time: devices repeat their announcements about every 30 seconds. A Dante device only announces a stream once a multicast flow exists for it, so make one in Dante Controller first.

## Listen

```
anyway receive "NAME" --interface 192.0.2.10 --no-serve --play
```

`NAME` is part of the name that `discover` printed. If it fits more than one stream, Anyway Stream lists them and stops: use more of the name. The audio plays on the default sound output. Stop with Ctrl-C.

Once a second, a status line is printed. Read it like this:

- `PTP locked` is what you want. `PTP unlocked` means the clock has not locked yet, which takes a few seconds.
- `pkt/s` is 1000 for 1 ms packets. 0 means the stream stopped.
- `lost` should stay at 0 on a wired link.
- `late` should stay at 0. If it climbs, the network is delaying audio.
- `peak` is the loudest sample in the last second.

## Send a tone

```
anyway send --interface 192.0.2.10 --name "My Tone" --no-serve --tone 440 --level -20 --channels 2
```

This announces a stream called "My Tone" and sends a 440 Hz sine at -20 dBFS on two channels, as L24 at 48 kHz with 1 ms packets. In Dante Controller it appears as an AES67 transmitter. Subscribe a receiving channel of your device to it. Lower the volume first.

## What `--no-serve` means

PTP is the network's clock: the best clock on the network leads and the others follow. By default, on a wired link, Anyway Stream serves time whenever its own clock is the best one heard. It announces itself honestly as a computer's clock (priority1 250), so a Dante device in AES67 mode (249 on the project's bench) or a GPS-locked grandmaster (128) leads, and Anyway Stream follows. With `--no-serve` it only follows and never offers time. See [PTP basics and domains](PTP-basics-and-domains).

## Next

- [Receive a stream](Receive-a-stream), [Send a stream](Send-a-stream)
- Something wrong? [Troubleshooting](Troubleshooting)

Draws on: [docs/first-hour.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/first-hour.md), [docs/install.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/install.md), [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md) (`doctor`), [docs/TROUBLESHOOTING.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/TROUBLESHOOTING.md).
