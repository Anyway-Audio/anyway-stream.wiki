# Getting started

From nothing to hearing an AES67 stream and sending a tone.

## You need

- A computer with a wired network port. A USB adapter is fine.
- A switch that the computer and your audio device both plug into.
- One AES67 device, or a second computer with Anyway Stream. A Dante device needs AES67 mode: see [Dante and other AES67 devices](Dante-and-other-AES67-devices).

## 1. Install the `anyway` command

**Linux (x86-64, arm64, Raspberry Pi OS 64-bit) and Mac (Apple silicon).** No Rust needed:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-stream/main/scripts/install.sh -o install.sh
less install.sh      # read it first
sh install.sh
```

It checks the download ([how, and how to check more](Verify-a-download)) and puts `anyway` in `~/.local/bin`. It never runs `sudo`. On Linux it needs glibc 2.35 or later (Debian 12, Ubuntu 22.04) and the ALSA library (`libasound2`, or `libasound2t64` on newer Debian and Ubuntu).

**From crates.io**, with Rust 1.95 or later. Name the version, because it is a pre-release:

```
sudo dnf install gcc alsa-lib-devel               # Fedora
sudo apt install build-essential libasound2-dev   # Debian, Ubuntu, Raspberry Pi OS
xcode-select --install                            # Mac

cargo install anyway-cli@0.1.0-beta.15 --locked
```

**Windows:** the release page has a `.zip`, but Windows is not supported yet.

Neither way includes the sound cards. For those see [Use it as a sound card](Use-it-as-a-sound-card). Every detail is in [docs/install.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/install.md).

## 2. Linux only: permission and firewall

PTP uses UDP ports 319 and 320, which Linux keeps for root. Sending also wants real-time priority. Give the program both in one line:

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep ~/.local/bin/anyway
```

Use `~/.cargo/bin/anyway` if you installed with cargo. Run the line again after every update.

**Updating from 0.1.0-beta.7 or older?** If you keep a list of allowed clock leaders, read [this](PTP-basics-and-domains#new-clock-identities-from-010-beta9) first.

Then open the firewall: [Firewalls and switches](Firewalls-and-switches). A Mac needs neither step.

## 3. Find your wired interface

```
anyway interfaces
```

Each line has a name, an address, and `wired`, `wifi` or `unknown`. This wiki writes the wired address as `192.0.2.10`. Put yours in its place, every time.

## 4. Check the computer and the network

```
anyway doctor --interface 192.0.2.10
```

It prints `OK`, `WARN`, `FAIL` or `SKIP` for each check, with a one-line fix. It changes nothing and sends no PTP. More: [Troubleshooting](Troubleshooting#first-run-anyway-doctor).

## 5. See what is on the network

```
anyway discover --interface 192.0.2.10
```

Wait the full 35 seconds. Devices repeat their announcements about every 30 seconds.

## 6. Listen

```
anyway receive "NAME" --interface 192.0.2.10 --no-serve --play
```

`NAME` is part of a name that `discover` printed. Stop with Ctrl-C. A status line appears each second:

| In the line | Good |
|---|---|
| `PTP locked` | Yes. It takes a few seconds |
| `pkt/s` | 1000, for the usual 1 ms packets |
| `lost`, `late` | 0 on a wire |
| `peak` | The loudest sample in the last second |

## 7. Send a tone

```
anyway send --interface 192.0.2.10 --name "My Tone" --no-serve --tone 440 --level -20 --channels 2
```

This sends 440 Hz at -20 dBFS. Turn the receiver down first, then subscribe it to "My Tone".

`--no-serve` means this computer follows the network's clock and never leads. With no other clock on the network, `send --no-serve` stops after 15 seconds. Then leave `--no-serve` out, and this computer leads. See [PTP clocks, simply](PTP-basics-and-domains).

## Next

[Receive a stream](Receive-a-stream) · [Send a stream](Send-a-stream) · [Troubleshooting](Troubleshooting)
