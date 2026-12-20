# Anyway Stream

Anyway Stream is AES67 audio over IP, written in Rust. It is a library first. It also has a command, `anyway`, and virtual sound cards for Linux and macOS. (It was called Paradiso until 2026-12-17; the old `paradiso-*` crates are retired.)

AES67 is the standard that lets audio devices from different makers send sound to each other over an ordinary network. If you have a Dante device with AES67 mode turned on, or another AES67 device, Anyway Stream can listen to it and send to it.

> **Looking to install something and route audio?** As a user you want **Anyway Route**: one command on a Raspberry Pi, Linux or a Mac gives you a routing page for your AES67 and Dante devices. See [Install Anyway Route](https://github.com/Anyway-Audio/anyway-route/wiki/Getting-started). This project is a library and developer tools underneath it.

## Who it is for

- People who want to hear or record an AES67 stream from a computer.
- People who want a computer to send a tone or a sound input as an AES67 stream.
- Developers who want an AES67 library in Rust.

If you are new to the words, start with [Concepts](Concepts).

## Status: beta, with limits

The library and the command are in beta (`0.1.0-beta.4`). The sound cards are alpha and change on their own schedule. Windows is planned and not yet supported.

Please read these limits before you rely on it:

- It has been tested against one maker's stack only: Dante devices in AES67 mode. No RAVENNA device and no other maker's gear has been tried.
- Nobody has certified it, and it does not meet every clause of the standards yet. For SMPTE ST 2110-30 it implements levels A to CX, shown against hardware at Level A only (48 kHz, 1 ms, 2 channels) and on loopback for the rest.
- It is for a trusted local network. AES67 has no login and no encryption, and Anyway Stream cannot play encrypted (SRTP) streams.
- Flags of the command may change in any beta. Each change is noted in the CHANGELOG. They freeze at 1.0.

The reference lives in the repository's [docs/](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/README.md): the [platforms](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/platforms.md), [what works and what is not built yet](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md), and [hardware results](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/hardware-results.md). If this wiki and the repository disagree, the repository is right.

## Where to go

| I want to... | Page |
|---|---|
| Install it and run it once | [Getting started](Getting-started) |
| Listen to a stream | [Receive a stream](Receive-a-stream) |
| Send a tone or an input | [Send a stream](Send-a-stream) |
| Use it as a sound card | [Use it as a sound card](Use-it-as-a-sound-card) |
| Understand the clock | [PTP basics and domains](PTP-basics-and-domains) |
| Send on two networks | [ST 2022-7 redundancy](ST-2022-7-redundancy) |
| Change the sample rate or format | [Sample rates and formats](Sample-rates-and-formats) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Learn the words | [Concepts](Concepts) |
| See the other two projects | [How the three fit together](How-the-three-fit-together) |
| Help | [Contributing and help wanted](Contributing-and-help-wanted) |

## Links

- Repository: <https://github.com/Anyway-Audio/anyway-stream>
- Every command and flag: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md)
- Changes: [CHANGELOG.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/CHANGELOG.md)
- Security reports: [SECURITY.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/SECURITY.md) (privately, not in a public issue)
- Licence: GNU Affero General Public License 3.0 or later from 0.1.0-beta.3 on; releases already published keep theirs (MPL-2.0 from 0.1.0-alpha.3 to 0.1.0-beta.2, MIT or Apache-2.0 before). Commercial licences: [COMMERCIAL.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/COMMERCIAL.md). In short: [docs/licensing.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/licensing.md).

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/README.md), [docs/platforms.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/platforms.md), [docs/stability.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/stability.md), [docs/st2110-30.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/st2110-30.md).
