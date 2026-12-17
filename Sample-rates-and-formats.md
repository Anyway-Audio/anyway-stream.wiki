# Sample rates and formats

## What `send` can do

| Flag | Choices | Default |
|---|---|---|
| `--rate` | 44100, 48000, 88200, 96000, 176400, 192000 | 48000 |
| `--encoding` | L16, L24, L20, F32 | L24 |
| `--packet-time` (microseconds) | 125, 250, 333, 1000, 4000 | 1000 |
| `--channels` | 1 to 8 for 48 kHz L24 with 1 ms packets | 2 |

**Rates other than 48000 are tested on loopback only, not against hardware.** All hardware streams tried so far were 48 kHz, 2 channels.

More than 8 channels is allowed only in packets shorter than 1 ms (125, 250 or 333 microseconds), up to the payload limit.

## Encodings

- **L16 and L24** are the AES67 encodings.
- **L20** is RFC 3190 and is not AES67. AES67 and ST 2110-30 receivers may refuse it.
- **F32** is Paradiso's own 32-bit float format, for Paradiso to Paradiso only. Other makers' gear will refuse it. `discover` labels such a stream `[F32 (Paradiso only)]`.

Each encoding has its own default RTP payload type (97 for L16 and L24, 120 for L20, 122 for F32). `--payload-type` changes it. See the reference before changing it: a receiver set up by hand matches packets by payload type alone.

## 44.1 kHz

AES67's "1 ms" at 44.1 kHz is 48 frames, about 1.088 ms. The other packet times count the frames of the 48 kHz packet the same way.

## When resampling happens

- **Sound cards** run at the stream's own rate where the card and the system let them. Where they do not, the audio is resampled, and the command says so. Defaults stay 48 kHz and 1 ms.
- **Sound card clocks versus the network.** A sound card's clock is not the network's. Paradiso matches them by reading at a steered fractional rate through a windowed-sinc filter, so no sample is skipped or repeated.
- **`send --input`** is opened at the stream's rate when the input offers it. Otherwise it is opened at its own rate and resampled. On Linux the default device is often PipeWire's or PulseAudio's plug-in, which takes any rate and may convert. Only an ALSA `hw:` device is said to convert nothing.
- **The PipeWire card** asks the graph for the stream's rate. If PipeWire cannot move its graph, PipeWire resamples, and the status line says "resampled by PipeWire". At 44.1 kHz in a 48 kHz graph the README describes a regular dropped or silent cycle. Prefer a graph that runs at the stream's rate.

## Limits on receive

- Sample rates above 384 kHz are refused.
- A stream whose receive buffer would pass 64 MiB (for example more than 256 channels at 48 kHz) is refused.
- Integer sound cards (16, 24 or 32-bit) and float cards both work. Output is clamped to full scale, and samples that are not numbers become silence. `--card-headroom` lets a float card have samples beyond full scale.
- A 24-bit recording of a float stream is clipped at full scale. Use `--record-format f32` to keep every sample.

Draws on: [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md), [README.md](https://github.com/TheChaseFiore/paradiso/blob/main/README.md) ("State", "Measured" formats section), [docs/TROUBLESHOOTING.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/TROUBLESHOOTING.md).
