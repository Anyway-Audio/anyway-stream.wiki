# Card clock tools (Linux)

Some network cards have their own PTP clock: the ports of a Raspberry Pi 5, CM4 and CM5, and Intel i210 and i226 cards. `anyway phc` works with that clock. These commands never serve PTP.

**You do not need this page to send or receive audio.** `anyway` already uses the card's time stamps where it can.

| Command | What it does | Same job as |
|---|---|---|
| `anyway phc offset` | Measures the computer's clock against the card's. Changes nothing | |
| `anyway phc sys` | Keeps the computer's clock on the card's clock | phc2sys |
| `anyway phc gnss` | Keeps the card's clock on a GPS receiver's pulse | ts2phc |

Run `anyway phc sys --help` for the flags of each.

- `phc sys` changes the computer's clock, so it needs the right to do that (`CAP_SYS_TIME`). It refuses to run while chrony, ntpd, systemd-timesyncd, phc2sys or timemaster does the same job.
- `phc gnss` refuses to run beside ts2phc. With `--observe` it changes nothing and can run beside it.

**Measured** on one Raspberry Pi 5, 10-minute runs: `phc sys` kept the computer's clock within a median of 17 ns of the card's clock. phc2sys did the same, 17 ns.

`phc gnss` has been tested in simulation, not yet with a GPS receiver.

The reference: [docs/phc-tools.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/phc-tools.md). To build a GPS clock for a network, see [Anyway Clock](https://github.com/Anyway-Audio/anyway-clock/wiki).
