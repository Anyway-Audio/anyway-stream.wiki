# Send a stream

`paradiso send` announces a stream and sends it. By default it sends a test tone. It can also send a sound card input.

## A test tone

```
paradiso send --interface 192.0.2.10 --name "My Tone" --no-serve --tone 440 --level -20 --channels 2
```

## Send a sound input

```
paradiso devices
paradiso send --interface 192.0.2.10 --name "Mic" --no-serve --input
paradiso send --interface 192.0.2.10 --no-serve --input-device "USB"
```

The input is opened at the stream's rate when it offers it. Otherwise it is opened at its own rate and resampled, and the command says so at start. Even at the same rate the card's drift is steered out, so the samples sent are not the card's own, bit for bit.

## Where the stream goes

- The default destination is a multicast group in 239.69.x.y, made from this machine's address. `--dest` changes it.
- The default port is 5004 (`--port`).
- A multicast stream is announced over SAP. A stream sent to a unicast address (`--dest` set to one) is not announced. Give its receiver the description: `--sdp-out stream.sdp` writes it to a file (or `-` for standard output).

## The usual flags

| Flag | Default | Meaning |
|---|---|---|
| `--name` | `Paradiso tone` | The announced name |
| `--channels` | 2 | 1 to 8 for the default 48 kHz L24 with 1 ms packets |
| `--rate` | 48000 | See [Sample rates and formats](Sample-rates-and-formats) |
| `--encoding` | L24 | L16, L24, L20 or F32 (see the same page) |
| `--packet-time` | 1000 | In microseconds: 125, 250, 333, 1000 or 4000 |
| `--tone`, `--level` | 1000 Hz, -20 dBFS | For the test tone |
| `--seconds` | until Ctrl-C | |

Every flag is in [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md). Run `paradiso send --help` to be sure of your version.

## Sending needs a clock

A sent stream is timed by PTP. Without any master heard, `send` waits 6 seconds, then (on a wired link only) serves time as a clock of last resort. If it cannot serve (`--no-serve`, Wi-Fi or an unknown link), it stops after 15 seconds with an error that names `--grandmaster` and `--free-run`.

`--free-run` sends with no PTP at all, timed by this machine's own clock. Use it only for testing: receivers that rely on PTP may not agree about the time. See [PTP basics and domains](PTP-basics-and-domains).

## Sending on Wi-Fi

Don't. In the project's tests, a stream sent over Wi-Fi reached a Dante receiver in pieces. Send from a wired interface.

## Subscribing a device

Paradiso announces the stream. The receiving device chooses to subscribe to it. For Dante, that is done in Dante Controller, where the stream appears as an AES67 transmitter. On a Mac with both Wi-Fi and a wired adapter up, Dante Controller may listen to announcements on Wi-Fi only. Put it on the wired interface. This is a bench observation and not confirmed as the whole cause.

## Two networks

`--secondary-interface` sends every packet on a second network too. See [ST 2022-7 redundancy](ST-2022-7-redundancy).

Draws on: [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md) (`send`), [docs/first-hour.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/first-hour.md), [docs/TROUBLESHOOTING.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/TROUBLESHOOTING.md).
