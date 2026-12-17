# How the three fit together

Three open projects, by the same maintainer, make one stack for audio over IP. Each can be used alone.

| Project | Standard | Job | Status |
|---|---|---|---|
| [Paradiso](https://github.com/TheChaseFiore/paradiso) | AES67 (and ST 2110-30, ST 2022-7) | **The audio.** Sends and receives streams, follows or serves the clock, finds streams. A library, a command and virtual sound cards. | Library and command: beta. Sound cards: alpha. Windows: planned. |
| [Primo Mobile](https://github.com/TheChaseFiore/primo-mobile) | AES70 (OCA) | **The control.** Lets a controller read and change a device: its gain, its mute, its streams. Device side, controller side, a command-line controller (`oca`) and a web page. | Alpha. |
| [Cielo](https://github.com/TheChaseFiore/cielo) | Uses both | **The patching.** An engine that remembers what each endpoint should listen to and brings it back by itself after a restart or a pulled cable. | Alpha. The engine runs. The controller app does not exist yet. |

## In one picture

```
  a controller (any AES70 controller; Cielo's own app is not built yet)
        |
        |  AES70 / OCP.1 over TCP          <- Primo Mobile
        v
  the Cielo engine  -- patch file remembers the subscriptions
        |
        |  AES67 streams: RTP, SAP, PTP    <- Paradiso
        v
  other AES67 devices on the network (Dante devices in AES67 mode, other Paradiso machines)
```

## How they depend on each other

- **Cielo builds on Paradiso and Primo Mobile.** The engine uses Paradiso to receive, play and send AES67 streams and to follow PTP. It uses Primo Mobile's device side and network crates (`aes70-device`, `aes70-net`) to serve its AES70 control surface. At the time of writing it pins Paradiso `0.1.0-beta.2` and Primo Mobile `0.1.0-alpha.6`.
- **Primo Mobile's discovery builds on Paradiso.** Its optional DNS-SD discovery crate uses the multicast DNS engine of `paradiso-dns`.
- **Paradiso does not depend on the other two.** You can use it alone.
- **Primo Mobile does not need AES67.** You can use it to control any AES70 device, or to build one.

## Which one do I want?

- "I want to hear or send AES67 audio." Paradiso.
- "I want to control an AES70 device from code, a terminal or a web page, or build an AES70 device." Primo Mobile.
- "I want an endpoint that is patched over AES70 and remembers its patch." Cielo.

## What none of them does

None of them controls Dante devices. Pointing a Dante receiver at a stream still needs Dante Controller. None of them is a replacement for an installed Dante system. They are a way to add open endpoints beside one.

All three are for trusted networks. AES67 and AES70 have no login or encryption of their own here.

Draws on: the "family" sections of the three READMEs: [Paradiso](https://github.com/TheChaseFiore/paradiso/blob/main/README.md), [Primo Mobile](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md), [Cielo](https://github.com/TheChaseFiore/cielo/blob/main/README.md), and [cielo CHANGELOG.md](https://github.com/TheChaseFiore/cielo/blob/main/CHANGELOG.md) for the pinned versions.
