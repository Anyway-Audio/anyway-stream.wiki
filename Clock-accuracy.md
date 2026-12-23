# Clock accuracy

How exactly an Anyway computer follows a PTP clock, as far as we have measured it. **None of this is against true time.** That takes a GPS clock, which we don't have on the bench yet.

For scale: at 48 kHz, one sample lasts 21 µs (millionths of a second).

## On real networks

| Where | What we saw |
|---|---|
| Linux laptop, USB network adapter, following a Dante AVIO | 1 to 3 µs of jitter while a stream plays. About 200 µs with nothing else on the wire, still in lock. We don't know why yet |
| Mac, following a Dante AVIO | 19 µs of jitter, median. 57 µs at most in 8 hours, and never out of lock |
| Raspberry Pi 5, time stamps from the network card | 0.09 µs off, median. 0.23 µs without the card's stamps |

These are the program's own readings of how far it is from its leader. A delay that is longer one way than the other would not show in them.

## On simulated networks

Here the true error is known. Release 0.1.0-beta.9, real packets, software time stamps, three runs of 5 minutes each:

| Network | Typical error (median) | 99 % of the time under |
|---|---|---|
| Quiet | 2.0 µs | 10.8 µs |
| 10 % of the packets lost | 4.1 µs | 11 µs |
| Random delays | 21 µs | 41 µs |
| Busy 100 Mbit/s links | 157 µs | 234 µs |

The computer was busy with other work, so the last column is rough.

## What it means

- On a quiet wired network, the clock is well inside one sample.
- On a busy 100 Mbit/s network it is several samples off. Use gigabit, and a switch set up for audio: [Firewalls and switches](Firewalls-and-switches).
- Sound does not drop out because of this. The receiver holds more than that in reserve.

## Next

We have a version that does much better on busy networks: 19 µs in place of 157. It is not in a release, as it has not been checked all the way through. Work on it goes on when we can measure against a GPS clock.
