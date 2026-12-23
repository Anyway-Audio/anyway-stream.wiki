# Clock tools (Linux)

These commands set or measure a Linux computer's own clock: the one that tells the time of day.

**You do not need this page to send or receive audio.** `anyway` keeps audio in time by itself.

| I want to | Command | Same job as |
|---|---|---|
| Set the computer's clock from the network's PTP leader | `anyway ptp sys` | ptp4l, with phc2sys |
| See how far off it is, and change nothing | `anyway ptp sys --observe` | |
| Set the computer's clock from the network card's clock | `anyway phc sys` | phc2sys |
| Compare those two, and change nothing | `anyway phc offset` | |
| Set the network card's clock from a GPS receiver's pulse | `anyway phc gnss` | ts2phc |

None of them ever leads the network.

## The computer's clock from the network: `anyway ptp sys`

New in 0.1.0-beta.9. It needs no special network card.

**1. Look first.** This changes nothing, and can run beside the program that sets your clock now:

```
anyway ptp sys --observe --interface 192.0.2.10 --seconds 60
```

Each line has these, among others:

| In the line | Meaning |
|---|---|
| `system_offset_ns` | How far your clock is from the leader's, in billionths of a second |
| `leader` | The leader's clock identity |
| `traceable` | `time` in it: the leader says its time is true. `no`: it does not |
| `no_reading` | Why there was no measurement. `-` means there was one |

**2. Stop the program that sets the clock now.** `anyway ptp sys` refuses to run beside it. On Fedora:

```
sudo systemctl stop chronyd
```

On Debian, Ubuntu and Raspberry Pi OS it is often `systemd-timesyncd`.

**3. Start it:**

```
sudo ~/.local/bin/anyway ptp sys --interface 192.0.2.10
```

It runs until you stop it. Then start the other program again.

### Which leader it follows

Only one that says its time is true ("traceable"), such as a GPS clock. **A Dante device does not say so.** It is measured, and not followed: its time of day may be years off. `--untraceable` follows such a leader anyway, but not when its time is more than a second from yours.

### Protection against a wrong leader

- After the start, the clock is not moved by more than a second at once. The line then says `no_reading=step-refused`, with a note that begins `ALARM`. If the leader was right, start the command again.
- PTP has no passwords, so a false clock could still pull yours away slowly. If you know your leaders, name them:

  ```
  sudo ~/.local/bin/anyway ptp sys --interface 192.0.2.10 --ptp-allowed-grandmaster 00-00-5E-FF-FE-00-53-01
  ```

  Take the identity from `leader=` in step 1. A clock that copies a listed identity still gets through.

**How exact is it?** On simulated networks, 2 µs on a quiet one and 157 µs on a very busy one: [Clock accuracy](Clock-accuracy). We have not measured it on a real network while it sets the clock.

The reference: [docs/ptp-sys.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/ptp-sys.md).

## The network card's clock: `anyway phc`

Some network cards have a PTP clock of their own: the ports of a Raspberry Pi 5, CM4 and CM5, and Intel i210 and i226 cards.

```
sudo ~/.local/bin/anyway phc offset --phc eth0
sudo ~/.local/bin/anyway phc sys --phc eth0
```

- `phc sys` refuses to run while chrony, ntpd, systemd-timesyncd, phc2sys or timemaster does the same job.
- `phc gnss` refuses to run beside ts2phc. With `--observe` it changes nothing and can run beside it.
- `--oscillator` tells it how steady the crystal is: `crystal` (the default), `tcxo` or `ocxo`. Leave it out if you do not know.

**Measured** on one Raspberry Pi 5, 10-minute runs: `phc sys` kept the computer's clock within a median of 17 ns of the card's clock. phc2sys did the same, 17 ns. That was before 0.1.0-beta.9.

`phc gnss` has been tested in simulation, not yet with a GPS receiver.

The reference: [docs/phc-tools.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/phc-tools.md). To build a GPS clock for a network, see [Anyway Clock](https://github.com/Anyway-Audio/anyway-clock/wiki).
