# Receive a stream

`paradiso receive` receives one stream, reports its health, and can play it or record it.

## Pick the stream

`STREAM` is part of the stream's announced name:

```
paradiso discover --interface 192.0.2.10
paradiso receive --interface 192.0.2.10 --no-serve "Mixer" --play
```

If the name fits several streams, Paradiso never picks the first. It stops and lists them. Give the whole name as `discover` prints it, or the name and the sender's address:

```
paradiso receive "Mixer@192.0.2.20"
```

## Play or record

| Goal | Flag |
|---|---|
| Play on the default output | `--play` |
| Play on another output | `--device <ID or part of a name>` (list them with `paradiso devices`) |
| Record to a WAV file | `--wav out.wav` |
| Stop after a time | `--seconds 60` |

A WAV recording is 24-bit PCM, or 32-bit float for a float stream. `--record-format pcm24|f32` chooses. A recording stops, saying so, at the last whole frame within 4 GiB, which is the most a WAV file holds.

```
paradiso receive --interface 192.0.2.10 --no-serve "Mixer" --wav out.wav
```

## Find a stream without multicast

If the network keeps multicast down, there are three other ways, from most to least searching:

```
paradiso discover --dns-domain audio.example.com
paradiso receive "name" --dns-domain audio.example.com
paradiso receive --rtsp rtsp://192.0.2.20/by-name/Mix
paradiso receive --sdp stream.sdp
```

The last one needs no network search at all: it reads the description from a file. When more than one is given, `--sdp` wins, then `--rtsp`, then the name. RAVENNA discovery (multicast DNS and RTSP) has been run only against stand-ins, never a real RAVENNA device.

## Listen over Wi-Fi

A stream can be received without PTP, timed from its own packets. This is what a laptop on Wi-Fi needs:

```
paradiso receive "name" --interface 192.0.2.30 --stream-clock --play
```

The delay is steady but is not tied to the network's clock. The repository's tests say this is good for listening or measuring only. Use the 5 or 6 GHz band, and set the access point to send multicast to each client separately if it has such a setting. Sending, and following PTP, stay on a wired link.

## The delay

`--link-offset-ms` sets the delay from a sample's timestamp to its playout (0 to 2000; default 10, or the sound card's own delay plus 10 when playing). Raise it if packets arrive late.

## Streams Paradiso refuses

- Encrypted streams (SRTP) are marked `!` in `discover` and refused by `receive`. They are not played as noise. Turn the sender's encryption off to receive one.
- Sample rates above 384 kHz, and streams that would need a receive buffer over 64 MiB, are listed with `!` and not received.

## Reading the status line

See [Getting started](Getting-started) for the main fields. More detail on what each message means is in [Troubleshooting](Troubleshooting).

Draws on: [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md) (`receive`), [docs/TROUBLESHOOTING.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/TROUBLESHOOTING.md), [README.md](https://github.com/TheChaseFiore/paradiso/blob/main/README.md).
