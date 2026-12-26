# Compatibility

What Anyway Stream has been run on. Each line is one run on one set of gear, not a promise for yours.

**Who tested:** every result here is our own. Nobody else has sent a report yet. When one comes, it will be marked "reported".

- **Tested:** run on real gear, and it passed.
- **Partly:** only some of it, or only inside one computer.
- **No:** nobody has tried it.

## Devices

| Device | Status | What was seen |
|---|---|---|
| Dante AVIO USB-C adapter, AES67 mode: receiving from it | Tested | 8 hours on Linux and on a Mac, nothing lost. 10 minutes on a Raspberry Pi 5. On the Mac, 28,799,719 packets in one run. The device sent silence, so the sound itself was not checked |
| The same: playing our stream | Tested | From Linux, 5 minutes, a clean tone. Not from a Mac. A run meant for an hour was stopped after 20 minutes with 286 short holes: the sender now and then sent packets about 2 ms late, and the laptop's display driver was the cause. [More](Where-the-delay-comes-from#sending-to-a-dante-device) |
| The same: its clock | Tested | We follow it. It follows us when we are given a better priority |
| Other Dante devices | No | |
| Other makers' AES67 devices | No | |
| RAVENNA devices | No | Only against stand-ins |
| ST 2110-30 devices | No | Levels AX to CX only inside one computer |
| ST 2022-7 devices | No | Only Anyway to Anyway, inside one computer |

## Computers

| Computer | Status | What was seen |
|---|---|---|
| Linux, x86-64 | Tested | One laptop, Fedora 44 and 45, kernel 7.3, PipeWire 1.6. An hour each way with a Mac, every sample the same. Pulled cables, a sender switched off and on, and a 71 s sleep: it came back each time, with no restart |
| Raspberry Pi 5 | Tested | Debian 13. Received, and sent to another Pi, 10 minutes each, nothing lost. Two channels took 0.94 % of one core to receive, 2.2 % to send |
| Mac, Apple silicon | Tested | macOS 27.2 and 27.3 |
| Debian 13 | Partly | Installs in a clean container |
| Other Linux distributions | No | |
| Intel Mac | No | |
| Windows 11 | Partly | Sent a tone by cable to a Mac, a Linux laptop and a Raspberry Pi 5, 30 minutes, with one break of 0.16 s in the sender. No sound card tried. Not supported |

## Newer parts

| What | Status | What was seen |
|---|---|---|
| [Links between sites](Links-between-sites) | Partly | Hours inside one computer, with made-up losses. 5 minutes between a Mac and a Linux laptop over Tailscale |
| [`anyway ptp sys`](Clock-tools-on-Linux) | Partly | Inside one computer. How exact it is has not been measured |
| Path delay between neighbours (`p2p`) | Partly | Inside one computer, against `ptp4l` |
| [Build attestations](Verify-a-download) | Tested | The script and the commands on that page were run on 0.1.0-beta.9, on Linux |
| The Mac sound card of 0.1.0-beta.10: packets stamped when they are sent | Partly | On a Mac, sent and received in the same computer for a minute: 60,002 packets, none lost, 1.0 to 1.6 ms after their time stamp (4 ms before). The sound was silence. Not tried with a Dante device |

The long runs in the other tables were made with earlier versions.

## Networks

| Network | Status | What was seen |
|---|---|---|
| Wired, one managed switch | Tested | |
| 6 GHz Wi-Fi, receiving | Partly | 5 minutes, no packet lost. Three short dropouts heard. The delay settled at 118 ms, and at 232 ms after one stall |
| 2.4 GHz Wi-Fi, receiving | Partly | 4.3 % lost with multicast sent to each client separately, 94 % without |
| Wi-Fi, sending | Partly | A Dante receiver got it in pieces |
| Switch with IGMP snooping, various makers | No | |
| PTP-aware switch, dedicated grandmaster | No | |
| Taking over as clock leader | Partly | Three Anyway computers on one switch: the leader was stopped, the next took over. Not beside other makers' clocks |
| IPv6, PTP to one address | No | Not built. A [link between sites](Links-between-sites) can use private IPv6 addresses |
| Streams to one address | Partly | Sending, inside one computer. Asking a device to send one is not built |

The full record: [docs/hardware-results.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/hardware-results.md). Every product in short: [anyway.audio/compatibility](https://anyway.audio/compatibility/).

**Have something from a "No" line?** [Help wanted](Contributing-and-help-wanted) says what to run and send.
