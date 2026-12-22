# In development

**None of this is in a release.** Some of it is written and waiting, some is being written. It may change or be dropped. There are no dates.

- **PTP on the computer's own clock.** `anyway ptp sys`: keep a Linux computer's clock on a PTP leader's time, with no special network card.
- **Peer-to-peer path delay in PTP**, and IEEE 1588's two default profiles.
- **A compliance switch.** One setting that turns the [departures](Standards-and-departures) off, with an override for each.
- **A stream analyzer** that reads a network capture and says what is wrong with a stream.
- **Links between sites** over a VPN or the internet, with a larger buffer, repair of lost packets, and encryption.
- **The Windows sound card.** The driver's first stage is built. It is not joined to the audio engine.
- **Shared crates in one repository.** `anyway-dns`, `anyway-stream-proto` and `anyway-ptp-servo` now come from [Anyway Base](https://github.com/Anyway-Audio/anyway-base), under the same names (0.1.0-beta.8). Anyway Stream moves over to them with its next release.

What is out now: [CHANGELOG](https://github.com/Anyway-Audio/anyway-stream/blob/main/CHANGELOG.md). Every product's plan: [roadmap](https://anyway.audio/roadmap/).
