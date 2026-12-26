# Glossary

The words of network audio, in plain language. This is the shared glossary for every Anyway product. Words of one product only are in [Route's](https://github.com/Anyway-Audio/anyway-route/wiki/Concepts) and [Control's](https://github.com/Anyway-Audio/anyway-control/wiki/Concepts).

**AES67.** The standard that lets devices from different makers send each other audio over a network.

**AES70, OCA.** The standard for controlling audio devices over a network. See [Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki).

**AoIP.** Audio over IP: sound sent over an ordinary network.

**Channel.** One signal in a stream. Stereo is two channels.

**Attestation.** A signed note that says who built a file, and from what. See [Check a download](Verify-a-download).

**Class A, B, C.** In ST 2022-7, how far apart in time the two copies of a stream may be.

**Clock identity.** The eight-byte name of a PTP clock. Many are made from the network card's address. Those of Anyway Stream begin with `3A-A3-F8` from 0.1.0-beta.9 on.

**Dante.** Audinate's audio-over-IP system. Many Dante devices can also speak AES67, in "AES67 mode".

**Domain.** A number that keeps groups of PTP clocks apart.

**DSCP.** A mark on a packet that tells a switch how urgent it is.

**Follower, leader.** A follower takes its time from the leader. PTP texts also say slave and master.

**Flow.** Dante's word for a stream. A multicast AES67 flow is what other makers' gear can hear.

**Grandmaster.** The leader of a whole PTP domain.

**Holdover.** Keeping time by your own crystal after the leader is gone.

**IGMP.** How a receiver tells the switch which multicast streams it wants.

**IGMP snooping, querier.** Snooping: the switch sends each stream only to the ports that asked. Querier: the one device that keeps asking who still wants it.

**Jitter.** Uneven timing.

**L16, L24.** Audio stored as 16 or 24 bits a sample. L24 is usual.

**Link offset.** The delay between a sample's time stamp and its playout. See [Delay](Where-the-delay-comes-from).

**mDNS, DNS-SD.** Finding devices by name on a local network. Also called Bonjour.

**Multicast, unicast.** Multicast: one stream to a group address that many can hear. Unicast: one stream to one address.

**NMOS.** AMWA's standards for finding and connecting broadcast devices.

**Packet time.** How much sound one packet holds. 1 ms is usual.

**priority1.** The first number PTP clocks compare. Lower leads.

**PTP, IEEE 1588.** The protocol that gives a network one shared time. See [PTP clocks, simply](PTP-basics-and-domains).

**RAVENNA.** An audio-over-IP technology whose devices can exchange AES67 streams.

**RTP.** The packet format that carries the audio.

**SAP.** How AES67 streams are announced on a network.

**SDP.** The small text that describes a stream: name, address, format, clock.

**SMPTE ST 2110.** The broadcast standards for media over IP. Part 30 is audio, and builds on AES67.

**SMPTE ST 2022-7.** Sending the same packets over two networks. See [Redundant streams](ST-2022-7-redundancy).

**Virtual sound card.** A sound card that programs see, whose channels are network streams.

**Traceable time.** Time that comes from a true source, such as GPS. A clock says of itself whether its time is traceable.

**VLAN.** A separate network inside a switch.

**VPN.** A private tunnel between computers over the internet. Tailscale and WireGuard are two.
