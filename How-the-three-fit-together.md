# How the three fit together

Three open projects, by the same maintainer, make one stack for audio over IP, under the name Anyway Audio. Each can be used alone. (Until 2026-12-17 they were called Paradiso, Primo Mobile and Cielo.)

| Project | Standard | Job | Status |
|---|---|---|---|
| [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream) | AES67 (and ST 2110-30, ST 2022-7) | **The audio.** Sends and receives streams, follows or serves the clock, finds streams. A library, a command (`anyway`) and virtual sound cards. | Library and command: beta. Sound cards: alpha. Windows: planned. |
| [Anyway Control](https://github.com/Anyway-Audio/anyway-control) | AES70 (OCA) | **The control.** Lets a controller read and change a device: its gain, its mute, its streams. Device side, controller side, a command-line controller (`anyway-control`) and a web page. | Alpha. |
| [Anyway Route](https://github.com/Anyway-Audio/anyway-route) | Uses both | **The patching.** An engine (`anyway-route`) that remembers what each endpoint should listen to and brings it back by itself after a restart or a pulled cable. | Alpha. The engine runs. The controller app does not exist yet. |

## In one picture

```
  a controller (any AES70 controller; Anyway Route's own app is not built yet)
        |
        |  AES70 / OCP.1 over TCP          <- Anyway Control
        v
  the Anyway Route engine  -- patch file remembers the subscriptions
        |
        |  AES67 streams: RTP, SAP, PTP    <- Anyway Stream
        v
  other AES67 devices on the network (Dante devices in AES67 mode, other Anyway Stream machines)
```

## How they depend on each other

- **Anyway Route builds on Anyway Stream and Anyway Control.** The engine uses Anyway Stream to receive, play and send AES67 streams and to follow PTP. It uses Anyway Control's device side and network crates (`anyway-control-device`, `anyway-control-net`) to serve its AES70 control surface. At the time of writing its main branch pins `anyway-stream` `0.1.0-beta.3` and the `anyway-control-*` crates at `0.1.0-alpha.7`.
- **Anyway Control's discovery builds on Anyway Stream's DNS crate.** Its optional DNS-SD discovery crate (`anyway-control-discovery`) uses the multicast DNS engine of `anyway-dns`.
- **Anyway Stream does not depend on the other two.** You can use it alone.
- **Anyway Control does not need AES67.** You can use it to control any AES70 device, or to build one.

## Which one do I want?

- "I want to hear or send AES67 audio." Anyway Stream.
- "I want to control an AES70 device from code, a terminal or a web page, or build an AES70 device." Anyway Control.
- "I want an endpoint that is patched over AES70 and remembers its patch." Anyway Route.

## What none of them does

None of them controls Dante devices. Pointing a Dante receiver at a stream still needs Dante Controller. None of them is a replacement for an installed Dante system. They are a way to add open endpoints beside one.

All three are for trusted networks. AES67 and AES70 have no login or encryption of their own here.

Draws on: the "family" sections of the three READMEs: [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream/blob/main/README.md), [Anyway Control](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md), [Anyway Route](https://github.com/Anyway-Audio/anyway-route/blob/main/README.md), and the `Cargo.toml` files of Anyway Route's crates for the pinned versions.
