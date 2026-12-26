# Delay, and where it comes from

**About 50 ms from input to output, between two computers with Anyway Route and PTP (the shared network clock).** We measured it inside one computer, not yet over a cable. It is like standing 17 metres from a loudspeaker. It suits playback, zones, recording and broadcast feeds. It is too long for hearing yourself live, for in-ears and for playing together. For those, use your interface's own direct monitoring.

This page is for Anyway Stream and Anyway Route alike.

## Where 51 ms goes

| Part | ms |
|---|---|
| The sender waits until the sound card has handed over its audio | 25 |
| The network: about 1 for the packet, 9 to spare for a late one | 10 |
| The resampler, which matches the sound card's speed to the network's clock, reads ahead | 1 |
| One block: a sound card takes audio in portions, here of 10 ms | 10 |
| The output asks for each block before it plays it | 5 |
| **Together** | **51** |

With blocks of 5.3 ms it was 46 ms. Before Route 0.1.0-beta.4 the figures were 47 and 39: we made it longer so that a Dante device can play our sends.

**How it was measured:** on 22 December 2026, with the code for Route 0.1.0-beta.4. One short run for each figure, inside one laptop, with stand-ins for both sound cards. The last 5 ms is the stand-in's; a real card has its own figure. Not measured again since.

An older measurement, with Anyway Stream on 12 December: 58 ms from one program to another, through two virtual sound cards on one Linux laptop, without PTP.

## What changes it

These count from sending to output. Add 25 ms when an Anyway computer sends a sound input.

| | ms |
|---|---|
| Blocks of 10, 5.3, 2.7 or 1.3 ms | 26, 21.3, 18.7 or 17.3 |
| [Two network paths](ST-2022-7-redundancy), with PTP | 10 more; 50 more with `--redundancy-class b` |
| 6 GHz Wi-Fi, as the programs reported it | 118, and 232 after one stall (Stream). About 311 (Route, a test version; 34.5 by cable) |
| Bluetooth or AirPlay output | What it needs, on top. Tried only with a simulated output |

In Anyway Stream, `--link-offset-ms` sets the receiver's part and `--capture-delay-ms` the sender's 25. **In Route you cannot set the delay,** and there is no low-delay mode.

## Why so careful

The 25 and the 10 are our choice, not a rule of AES67.

- **The sender's 25:** the one real sound input we measured left only 1.9 to 2.8 ms of it unused.
- **The network's 10:** in an hour on a cable, the slowest of 3.6 million packets took 4.12 ms to a Linux laptop, and 3.38 ms to a Mac.

We tried less on a busy laptop, in four runs of 4 seconds for each setting. With 2 ms, three of the four had audio that came too late. With 10 ms, one had, too: 0.4 ms of silence. That does not tell us the right figure.

## Does it stay the same?

With PTP, a receiver plays each sample a fixed time after its time stamp, so the delay does not wander. If audio comes too late, or the card needs more, the delay can grow, with a gap. It does not shrink again by itself.

**Two computers are not always in step.** Each adds what its own sound card needs. In Anyway Stream, give them all the same `--link-offset-ms`, enough for the slowest card. Route has no such setting. A Route engine of 0.1.0-beta.3 or older is also 25 ms out of step with a newer one.

## Sending to a Dante device

The Dante AVIO we tried, in AES67 mode, allows 2 ms from the time stamp.

- **The stamp** must say when the sound was sent. In Route it does, from 0.1.0-beta.4. `anyway send --input` stamps the moment of capture, 26 ms before the packet arrives, so we expect such a device to drop it all. We have not tried. A tone and, on Linux, `--card` are stamped when sent.
- **The sender** must be punctual. One laptop now and then sent two packets about 2 ms late, and the AVIO dropped 1 or 2 ms of sound 286 times in 20 minutes. The cause was the laptop's display driver.
- **The switch** must not hold packets up. With its AES67 profile off, Dante Controller showed a peak of 20.6 ms, and the sound crackled. With it on: 1.3 ms, and clean. See [Firewalls and switches](Firewalls-and-switches#the-switch).

## Changing a route takes longer

That is a wait, not a delay in the sound. Route 0.1.0-beta.5, 200 changes of each kind, inside one computer, medians:

| The new source | Heard after | Silence between |
|---|---|---|
| Not received yet | About 390 ms | 342 ms |
| Already received | About 230 ms | None: one fades into the other |

With PTP, 4 of 1,800 changes had a click. We do not know why.

Anyway Stream 0.1.0-beta.16 shortens this, tested with a simulated card. Route 0.1.0-beta.7 does not have it yet.

## What we don't know

- The whole way, from a real input to a real output through two computers, measured with a cable.
- The same through a Mac or through Windows.
- How little a quiet computer could do with.

We would try smaller blocks first, then a network allowance taken from how late packets really come. These are ideas, not promises.

**Sources:** Stream's [design notes](https://github.com/Anyway-Audio/anyway-stream/blob/v0.1.0-beta.16/docs/how-it-works.md), [hardware results](https://github.com/Anyway-Audio/anyway-stream/blob/v0.1.0-beta.16/docs/hardware-results.md) and [Linux sound card](https://github.com/Anyway-Audio/anyway-stream/blob/v0.1.0-beta.16/docs/linux-sound-card.md); Route's [changes](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md) and [hardware results](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/hardware-test-results.md).
