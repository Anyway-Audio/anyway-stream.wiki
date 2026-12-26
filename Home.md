# Anyway Stream

Anyway Stream sends and receives AES67 network audio, in time with the network's PTP clock. It is a Rust library, a command called `anyway`, and virtual sound cards for Linux and macOS.

> **Want to route audio from a web page?** Install [Anyway Route](https://github.com/Anyway-Audio/anyway-route/wiki/Getting-started). It uses this project underneath.

**Newest release: 0.1.0-beta.16.** The library and the command are beta. The sound cards are alpha. Windows is not supported yet.

> **New in 0.1.0-beta.16**
>
> - **A stream that plays goes on playing** until the stream that replaces it is there. Before, a new stream could cut off the sound while its own audio was not there yet.
> - **A computer in two networks hears only the network it listens in** (Linux). Before, with the same multicast group in both, a receive could play, or list, a device of the wrong one.
> - **A network port that is moved or plugged in again is followed.** A receive or a PTP clock goes on within about a second.
> - **A stranger on the second path of a redundant pair is not played** when the true sender is silent for a moment.
> - **A full list of streams (SAP) leaves room for new devices.**
> - **A sound input asks for real-time priority** (Linux), so a busy computer holds it off less: fewer late stamps and double clicks.
> - **For programmers:** `PlayerStats::start()`, for a program that took a young stream for one not heard. [Use the crates](Use-the-crates#new-in-010-beta16).
> - **Known fault:** `anyway link` over a long line can lose the sound one way for up to about 31 seconds when the path changes. [Links between sites](Links-between-sites#known-fault).
>
> Nothing breaks. Update from 0.1.0-beta.15 as it is.

In 0.1.0-beta.15:

- **A cleaner change from one stream to another** on an output: a smooth 5 ms fade in place of 10 ms.
- **No double click in a send** when a busy computer held the sound card's thread. If the card really lost audio, a send is silent a little longer than before.
- **A stream sent on two paths keeps its pitch** when a path is lost or comes back, and the sound is back in 0.4 to 1.3 seconds after a cable is plugged in again (before: 3 to 29). Measured with a virtual switch, not a real one.
- **`anyway receive NAME` plays only the sender the stream names.** A stream that a gateway passes on unchanged is no longer played this way: receive it from a description file (`--sdp`) without its `a=source-filter` line. [Receive a stream](Receive-a-stream).
- **For programmers:** a list of sound outputs, and opening one by its ID. [Use the crates](Use-the-crates#in-010-beta15).

Nothing breaks. Update from 0.1.0-beta.14 as it is.

In 0.1.0-beta.14:

- **Silence that stayed is gone.** On Wi-Fi, a stream could stay silent for good when the output became slower and the network too. It comes back now, within 0.2 seconds.
- **Outputs with a long delay,** such as Bluetooth or AirPlay, stayed silent when the stream was timed by PTP. They should play now. Tested with a simulated output, not with a real one.
- **Silence, not noise,** when a sender changes its format before it says so.
- `anyway discover` says "announced by" when another computer announces a stream than the one it names. For programmers: [what to do with it](Use-the-crates#who-announced-this-stream).

> **Do you come from 0.1.0-beta.12 or older? Please update, above all on Linux.** Two faults are mended:
>
> - **On Linux,** everything you send from a sound card could fall silent for about a second, every few minutes. In every version from 0.1.0-alpha.4 to 0.1.0-beta.12. [Do I have it?](Troubleshooting#all-sends-fall-silent-for-a-second-linux)
> - **After a night of silence,** a stream that came back could stop the sound for 2 to 5 seconds, once. Up to 0.1.0-beta.11. [Who meets it](Troubleshooting#the-sound-goes-away-for-seconds).

New in 0.1.0-beta.12:

- **Playing takes less of the computer:** a quarter to a half of the processor time it did, with exactly the same sound. Measured on two PCs and a Raspberry Pi 5, not yet on a Mac. On the Pi 5, mixing 31 stereo streams takes about a quarter of one processor core. Receiving them and keeping time come on top.
- **A security fix for `--dns-domain`.** Do you use it? [Read this](Receive-a-stream#if-you-use---dns-domain).
- **For programmers:** received sound can be [sent on](Use-the-crates#new-in-010-beta12), and a stream can keep only the channels you use, to save memory.

> **Before you update: do you keep a list of clocks that may lead?** Every Anyway Stream clock has a new PTP identity from 0.1.0-beta.9, so an old list refuses the clock it should allow. [What to do, step by step](PTP-basics-and-domains#new-clock-identities-from-010-beta9). If you never made such a list, you need to do nothing.

## Start here

| I want to... | Page |
|---|---|
| Install it and hear a stream | [Getting started](Getting-started) |
| Listen to a stream, or record it | [Receive a stream](Receive-a-stream) |
| Send a tone or an input | [Send a stream](Send-a-stream) |
| Understand the clock | [PTP clocks, simply](PTP-basics-and-domains) |
| Know how long the delay is | [Delay](Where-the-delay-comes-from) |
| Set the firewall and the switch | [Firewalls and switches](Firewalls-and-switches) |
| Use Dante or other AES67 devices | [Dante and other AES67 devices](Dante-and-other-AES67-devices) |
| Send on two networks at once | [Redundant streams (ST 2022-7)](ST-2022-7-redundancy) |
| Give programs a network sound card | [Use it as a sound card](Use-it-as-a-sound-card) |
| Change the rate or the format | [Sample rates and formats](Sample-rates-and-formats) |
| Send audio to another site over a VPN | [Links between sites](Links-between-sites) |
| Set a Linux computer's clock from PTP | [Clock tools (Linux)](Clock-tools-on-Linux) |
| Check that a download is ours | [Check a download](Verify-a-download) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Look up a word | [Glossary](Concepts) |
| See what has been tested | [Compatibility](Compatibility) |
| Read our answers to seven standards | [Keep to the standard](Keep-to-the-standard#our-statements) |
| See which parts of the standards it follows | [Standards and departures](Standards-and-departures) |
| Turn the departures off | [Keep to the standard](Keep-to-the-standard) |
| Use the library | [Use the crates](Use-the-crates) |
| See what is being built | [In development](In-development) |

## Read this before you rely on it

- Hardware tests so far are against one maker's devices: Dante, in AES67 mode. See [Compatibility](Compatibility).
- Nobody has certified it. It does not meet every clause of the standards. See [Standards and departures](Standards-and-departures).
- It is for a network you trust. AES67 has no login and no encryption.
- `ptp`, `receive`, `send` and `card` can serve the network's clock. On a network with live audio, use `--no-serve` until you have read [PTP clocks, simply](PTP-basics-and-domains).

## The family

Anyway Stream is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](https://github.com/Anyway-Audio/anyway-route/wiki/How-the-products-fit-together).
