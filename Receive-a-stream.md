# Receive a stream

`anyway receive` receives one stream, reports its health, and can play it or record it.

## Pick the stream

`STREAM` is part of the stream's announced name:

```
anyway discover --interface 192.0.2.10
anyway receive --interface 192.0.2.10 --no-serve "Mixer" --play
```

If the name fits several streams, Anyway Stream never picks the first. It stops and lists them. Give the whole name as `discover` prints it, or the name and the sender's address:

```
anyway receive "Mixer@192.0.2.20"
```

## Play or record

| Goal | Flag |
|---|---|
| Play on the default output | `--play` |
| Play on another output | `--device <ID or part of a name>` (list them with `anyway devices`) |
| Record to a WAV file | `--wav out.wav` |
| Stop after a time | `--seconds 60` |

A WAV recording is 24-bit PCM, or 32-bit float for a float stream. `--record-format pcm24|f32` chooses. A recording stops, saying so, at the last whole frame within 4 GiB, which is the most a WAV file holds.

```
anyway receive --interface 192.0.2.10 --no-serve "Mixer" --wav out.wav
```

## Find a stream without multicast

If the network keeps multicast down, there are three other ways, from most to least searching:

```
anyway discover --dns-domain audio.example.com
anyway receive "name" --dns-domain audio.example.com
anyway receive --rtsp rtsp://192.0.2.20/by-name/Mix
anyway receive --sdp stream.sdp
```

The last one needs no network search at all: it reads the description from a file. When more than one is given, `--sdp` wins, then `--rtsp`, then the name. RAVENNA discovery (multicast DNS and RTSP) has been run only against stand-ins, never a real RAVENNA device.

## Listen over Wi-Fi

A stream can be received without PTP, timed from its own packets. This is what a laptop on Wi-Fi needs:

```
anyway receive "name" --interface 192.0.2.30 --stream-clock --play
```

The delay is steady but is not tied to the network's clock. The repository's tests say this is good for listening or measuring only. Use the 5 or 6 GHz band, and set the access point to send multicast to each client separately if it has such a setting. Sending, and following PTP, stay on a wired link.

## The delay

`--link-offset-ms` sets the delay from a sample's timestamp to its playout (0 to 2000; default 10; when playing, what the sound card needs plus 10, or plus 60 while the stream is timed from its own packets). Raise it if packets arrive late. The exact rule is in [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#anyway-receive-stream).

## When the sender's clock is wrong

A stream timed by PTP is watched for a sender whose clock is not this network's PTP time (for example one following another grandmaster). If its packets drift by more than 10 ppm against PTP, `receive` says `Sync failure: ...` and from then on plays the stream timed from its own packets. `--sync-failure report` only says it and stays on PTP. The thresholds are provisional; how it decides is in [docs/how-it-works.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md#synchronisation-failure).

## Streams Anyway Stream refuses

- Encrypted streams (SRTP) are marked `!` in `discover` and refused by `receive`. They are not played as noise. Turn the sender's encryption off to receive one.
- Sample rates above 384 kHz, and streams that would need a receive buffer over 64 MiB, are listed with `!` and not received.

## Reading the status line

See [Getting started](Getting-started) for the main fields. More detail on what each message means is in [Troubleshooting](Troubleshooting).

Draws on: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md) (`receive`), [docs/TROUBLESHOOTING.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/TROUBLESHOOTING.md), [docs/how-it-works.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md).
