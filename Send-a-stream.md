# Send a stream

`anyway send` announces a stream and sends it. Send from a cable, never from Wi-Fi: over Wi-Fi a Dante receiver got it in pieces.

## A test tone

```
anyway send --interface 192.0.2.10 --name "My Tone" --tone 440 --level -20 --channels 2
```

## A microphone or line input

```
anyway devices
anyway send --interface 192.0.2.10 --name "Mic" --input
anyway send --interface 192.0.2.10 --name "Mic" --input-device "USB"
```

`--input` takes the default input. `--input-device` takes one by part of its name.

## What programs play

Use a sound card: [Use it as a sound card](Use-it-as-a-sound-card).

## The usual flags

| Flag | Default | Notes |
|---|---|---|
| `--name` | `Anyway tone` | What receivers see |
| `--channels` | 2 | 1 to 8 with 1 ms packets |
| `--rate` | 48000 | [Sample rates and formats](Sample-rates-and-formats) |
| `--encoding` | L24 | |
| `--packet-time` | 1000 | In microseconds: 125, 250, 333, 1000 or 4000 |
| `--dest` | a group in 239.69.x.y | Where the stream goes |
| `--port` | 5004 | |
| `--seconds` | until Ctrl-C | |

A stream to one address (unicast) is not announced. Write its description with `--sdp-out stream.sdp` and give that file to the receiver.

**Do not send to a public address.** The stream is neither encrypted nor repaired on the way, and the command warns you. For another site, use a [link](Links-between-sites). `--ttl N` sets how many routers the packets may pass.

## A send needs a clock

- **A better clock is heard:** `send` follows it.
- **None is heard, on a cable:** after 6 seconds this computer leads, and the stream starts.
- **None is heard, with `--no-serve` or on Wi-Fi:** it stops after 15 seconds and says so.
- **For a test with no clock at all:** `--free-run`.

See [PTP clocks, simply](PTP-basics-and-domains).

## Make a device play it

The receiver decides. In Dante Controller, subscribe a channel to the stream: [Dante and other AES67 devices](Dante-and-other-AES67-devices). Another computer with Anyway can use `anyway receive`, or Anyway Route's page.

Send on two networks: [Redundant streams](ST-2022-7-redundancy). Every flag: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#anyway-send).
