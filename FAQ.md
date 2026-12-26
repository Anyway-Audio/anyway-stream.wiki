# FAQ

**Do I need this, or Anyway Route?**
To route audio from a web page, [Anyway Route](https://github.com/Anyway-Audio/anyway-route/wiki). To receive, send or test from a terminal, or to write a program, Anyway Stream.

**Does it work with Dante?**
With Dante devices in AES67 mode. See [Dante and other AES67 devices](Dante-and-other-AES67-devices).

**Does it work over Wi-Fi?**
Listening, yes, with `--stream-clock`. Sending and the clock, no.

**Will it take over my network's clock?**
Only if no better clock is heard, and only on a cable. `--no-serve` stops it from ever leading. See [PTP clocks, simply](PTP-basics-and-domains).

**Can it play encrypted streams?**
No. It lists them with `!` and refuses them.

**How long is the delay?**
10 ms from the time stamp to the playout by default, plus what your sound card needs. From an input to an output it is about 50 ms: [where it comes from](Where-the-delay-comes-from).

**Is it AES67 compliant? Is it certified?**
Nobody has certified it. It implements AES67, with the departures listed in [Standards and departures](Standards-and-departures). We publish [our own answers](Keep-to-the-standard#our-statements) to seven standards, requirement by requirement.

**Does it work across the internet?**
Between two sites joined by a VPN, yes: [Links between sites](Links-between-sites). The link itself does not encrypt the audio, so without a VPN, no.

**I updated, and my list of allowed clock leaders stopped working.**
Clocks have new identities from 0.1.0-beta.9. Make the list again: [the steps](PTP-basics-and-domains#new-clock-identities-from-010-beta9).

**Is there a 0.1.0-beta.8?**
No. It was tagged and never released. Take the newest one.

**What about 0.1.0-beta.11?**
It was withdrawn, and is not on crates.io. It has [a fault that can take the sound away](Troubleshooting#the-sound-goes-away-for-seconds). Take the newest one.

**Windows?**
Not supported yet. The command has sent a tone from a Windows 11 PC to a Mac, a Linux laptop and a Raspberry Pi for 30 minutes, with one break of 0.16 seconds. No sound card has been tried there.

**Intel Mac?**
There is no ready-made program and nobody has tried one. You can build it from source.

**What does it cost?**
Nothing. It is free software under AGPL-3.0-or-later. A maker who cannot ship AGPL code can ask for a [commercial exception](https://github.com/Anyway-Audio/anyway-stream/blob/main/COMMERCIAL.md).

**Which commands existed before?**
It was called Paradiso until 2026-12-17. The old `paradiso` crates are retired.
