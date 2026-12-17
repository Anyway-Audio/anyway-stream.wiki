# Paradiso

Paradiso is AES67 audio over IP, written in Rust. It is a library first. It also has a command, `paradiso`, and virtual sound cards for Linux and macOS.

AES67 is the standard that lets audio devices from different makers send sound to each other over an ordinary network. If you have a Dante device with AES67 mode turned on, or another AES67 device, Paradiso can listen to it and send to it.

## Who it is for

- People who want to hear or record an AES67 stream from a computer.
- People who want a computer to send a tone or a sound input as an AES67 stream.
- Developers who want an AES67 library in Rust.

If you are new to the words, start with [Concepts](Concepts).

## Status: beta, with limits

The library and the command are in beta (`0.1.0-beta.2`). The sound cards are alpha and change on their own schedule. Windows is planned and not yet supported.

Please read these limits before you rely on it:

- It has been tested against one maker's stack only: Dante devices in AES67 mode. No RAVENNA device and no other maker's gear has been tried.
- Nobody has certified it, and it does not meet every clause of the standards yet.
- It is for a trusted local network. AES67 has no login and no encryption, and Paradiso cannot play encrypted (SRTP) streams.
- Flags of the command may change in any beta. Each change is noted in the CHANGELOG. They freeze at 1.0.

The full platform table and the list of what is not built are in the [README](https://github.com/TheChaseFiore/paradiso/blob/main/README.md) (see "Platforms" and "State"). If this wiki and the repository disagree, the repository is right.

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

- Repository: <https://github.com/TheChaseFiore/paradiso>
- Every command and flag: [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md)
- Changes: [CHANGELOG.md](https://github.com/TheChaseFiore/paradiso/blob/main/CHANGELOG.md)
- Security reports: [SECURITY.md](https://github.com/TheChaseFiore/paradiso/blob/main/SECURITY.md) (privately, not in a public issue)
- Licence: GNU Affero General Public License 3.0 or later from the release after 0.1.0-beta.2; Mozilla Public License 2.0 for releases already published (MIT or Apache-2.0 up to 0.1.0-alpha.2). Commercial licences: [COMMERCIAL.md](https://github.com/TheChaseFiore/paradiso/blob/main/COMMERCIAL.md)

Draws on: README.md, docs/STATUS.md, docs/stability.md (links on each page below).
