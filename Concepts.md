# Concepts

A plain-language glossary for someone new to audio over IP (AoIP).

**AoIP.** Sending digital audio over an ordinary network (Ethernet and IP) instead of audio cables.

**AES67.** A standard from the Audio Engineering Society for carrying audio over IP so that devices from different makers can exchange it. Dante, RAVENNA and others have their own systems. AES67 is the common ground. Dante devices have an "AES67 mode" you turn on.

**SMPTE ST 2110-30.** The part of the ST 2110 family that carries audio. It is built on AES67. Anyway Stream implements levels A to CX, shown against hardware at Level A only; nobody has certified it. What is met, clause by clause: [docs/st2110-30.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/st2110-30.md).

**RTP.** The packet format that carries the audio samples. Each packet holds a short slice of sound, for example 1 ms.

**Packet time.** How much sound one packet holds. AES67's usual is 1 ms. A shorter packet time means less delay, and more packets.

**Encoding (L16, L24).** How each sample is stored: 16 or 24 bits. L24 is the usual. L20, AM824 (whole AES3 signals, SMPTE ST 2110-31) and F32 (float) also exist in Anyway Stream, but are not AES67.

**Multicast.** Sending one stream to a group address so that many receivers can listen, and the network copies it only where needed. AES67 streams are usually multicast, in groups like 239.69.x.x.

**Unicast.** Sending a stream to one address.

**IGMP.** How receivers tell the network which multicast groups they want. A switch or router asks "who still wants this group?" every so often. A receiver that does not answer is dropped. This is why a firewall that blocks IGMP stops a stream after about a minute.

**IGMP snooping and querier.** A switch feature that sends a group only to ports that asked for it. It needs a querier on the network to work.

**SDP.** A small text description of a stream: its name, address, port, format, and clock. A receiver reads it to know how to listen.

**SAP.** A way to announce SDP descriptions on the network (multicast, UDP port 9875). `anyway discover` listens for SAP.

**RAVENNA discovery.** Finding streams through multicast DNS and RTSP instead of SAP. Anyway Stream supports it but has never run it against a real RAVENNA device.

**DNS-SD / mDNS.** Finding services by name on a local network. Anyway Stream can also ask an ordinary DNS server for a domain's sessions (`--dns-domain`).

**PTP (IEEE 1588).** The protocol that gives every device on the network the same clock. See [PTP basics and domains](PTP-basics-and-domains).

**Grandmaster.** The device whose clock everyone follows.

**Domain.** A numbered PTP group. Devices in different domains do not hear each other. AES67 usually uses domain 0.

**Media clock.** The clock that says which sample is which. A stream carries a timestamp so a receiver can play each sample at the right moment.

**Link offset (playout delay).** How long a receiver waits after a sample's timestamp before playing it. It gives late packets time to arrive.

**Jitter.** Variation in timing. High PTP jitter or high packet jitter causes trouble.

**Resampling.** Converting between two sample rates, or between two clocks that run at slightly different speeds.

**ST 2022-7.** Seamless protection switching: send the same stream on two networks and take whichever packet arrives first. See [ST 2022-7 redundancy](ST-2022-7-redundancy).

**Dante.** A commercial AoIP system. Many Dante devices can run in AES67 mode. Dante Controller is its control program.

**AES70 / OCA.** A control standard for audio devices: how to read and set gain, mute and so on. See [Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki).

**Sound card, virtual.** A card that programs see like any other, but whose channels are network streams. See [Use it as a sound card](Use-it-as-a-sound-card).

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/README.md), [docs/how-it-works.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md), [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md), [docs/TROUBLESHOOTING.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/TROUBLESHOOTING.md). Definitions of general terms are the editor's plain wording, not quotations from any standard.
