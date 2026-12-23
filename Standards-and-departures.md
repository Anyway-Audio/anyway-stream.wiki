# Standards and departures

What Anyway Stream implements, and where it departs. It was written against the text of the standards, clause by clause. **Nobody has certified it, and we do not claim that it meets every clause.** Numbers are clause numbers.

To turn departures off, use `--conformance`: [Keep to the standard](Keep-to-the-standard). Our answers to seven standards, requirement by requirement, are [there](Keep-to-the-standard#our-statements) too.

| Standard | In short |
|---|---|
| AES67-2023 | Implements it, with the departures below |
| SMPTE ST 2110-30:2025 | Implements levels A to CX. Level A is shown against hardware, the rest inside one computer |
| SMPTE ST 2110-10:2022 | Implements what an audio device needs. No IPv6. `TSMODE` and `TSDELAY` are written only with `--timestamp-mode` |
| SMPTE ST 2110-31:2022 | Implements AES3 in AM824. Sends and plays PCM only |
| SMPTE ST 2022-7:2019 | Implements sending and receiving, classes A and B. Not class C |
| IEEE 1588-2019 (PTP) | Implements an ordinary clock, with the departures below |
| SMPTE ST 2059-2:2021 | Implements a follower. Never a grandmaster |
| RAVENNA discovery | Finds and lists sessions. Never tried with a RAVENNA device |
| RFC 2974 (SAP) | Implements it, with the departures below |

## PTP

| The standard | Anyway Stream | Off with `--conformance aes67=strict`? |
|---|---|---|
| priority1 is 128 by default (AES67 A.2.2) | 250, so a computer ranks behind real devices | Yes |
| Announce every 2 s by default (AES67 A.2.2) | Every second | Yes |
| A leader is dropped after 3 missed Announces (AES67 A.2.2) | After 4, and never under 6 s | Yes |
| A better clock takes over at once (1588 9.3.3) | It follows until locked, then takes over, so the time does not jump | Yes |
| A clock may lead as soon as its leader is gone (1588 9.2.6.12) | It waits, up to 64 s, while a better clock heard lately may return | Yes |
| A worse Announce from the leader counts at once | Only the second in a row counts | Yes |
| A new leader is weighed by what it announces (1588 9.3.2.3, 9.3.3) | It is followed once it really sends time | Yes, from 0.1.0-beta.10 |
| All port states of the full state machine (1588 9.2.5) | Three are missing: FAULTY, DISABLED and PASSIVE | No |
| Clocks not chosen are forgotten (1588 9.3.2.3) | They are remembered, so that the next best is followed at once | Yes, from 0.1.0-beta.12 |
| Time comes from PTP (AES67 4.0) | With no lock after 15 s, a stream is played by its own timing | Yes |
| A receiver does not join a stream of another PTP domain (AES67 8.2) | It joins that domain | No |

Path delay is measured end to end by default, and between neighbours with `--ptp-delay-mechanism p2p`.

Messages with transportSpecific bit 0 set (1588-2008 D.4) are ignored.

## Streams

| Point | Anyway Stream |
|---|---|
| A packet more than 17 packet times late (AES67 7.5) | Sent all the same, up to 100 ms late, so that a receiver with enough buffer loses nothing. Skipped with `aes67=strict`, from 0.1.0-beta.10 |
| A sender stops when told that a packet did not fit (AES67 6.1.2 recommends it) | It goes on, on purpose. Anyone on the network can send that message, and nobody there may stop a show. Tried on Linux only |
| No packet is cut in pieces (ST 2110-10 6.3) | A stream too large for the interface goes in pieces, with a warning. Refused with `strict`, from 0.1.0-beta.12 |
| RTCP (AES67 recommends it) | Not sent |
| IPv6 (ST 2110-10 recommends it) | Not built |
| Unicast set-up by SIP (AES67 clause 10.1) | Not built. Exchange SDP instead |
| Sender timing at 125 µs packets | Inside the required 17 packet times on Linux, inside one computer. The recommended 1 packet time is not shown |
| DSCP marks and IGMP | Set. Checked on the packets between two networks made inside one computer. Not on a real switch |
| SAP announcements (RFC 2974 3.1, 3.2) | Every 30 s, as AES67 devices do, not every 300 s. A stream is forgotten after at most an hour |
| L20 and F32 | Outside AES67. Off unless you ask |

## The detail

- [ST 2110-30, clause by clause](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/st2110-30.md)
- [Where PTP departs, and why](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md#ptp-where-the-defaults-depart-from-aes67-and-ieee-1588)
- [What is not built](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md#not-built-yet)
- [Our statements](Keep-to-the-standard#our-statements): AES67, ST 2110-10, -30 and -31, ST 2022-7, IEEE 1588 and ST 2059-2
- [Every known departure, by standard](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/README.md)

Control standards (AES70, NMOS): [Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki/Standards-and-departures).
