# Keep to the standard: `--conformance`

Anyway departs from the standards in some places, on purpose. For example, a computer ranks itself behind real devices when a clock leader is chosen. Most people should leave that as it is.

If a plant, a test or a contract asks for the standard's own behaviour, use this switch. New in 0.1.0-beta.9.

## Use it

For AES67:

```
anyway ptp --interface 192.0.2.10 --no-serve --conformance aes67=strict
```

It works the same with `send` and `receive`. Up to 0.1.0-beta.9 the short form was refused: write `anyway,aes67=strict` there.

| For | Add |
|---|---|
| AES67 | `--conformance aes67=strict` |
| PTP (IEEE 1588) | `--conformance ptp=strict` |
| ST 2110-10, -30 or -31 | `--conformance st2110-30=strict --ptp-profile st2059-2` (with the part you need) |
| Every standard at once | `--conformance strict` |

For ST 2110 the second flag is needed: it sets the clock as broadcast plants run it. Without it, a warning says so.

## What it does

- The clock uses AES67's own default values, and IEEE 1588's own rules for choosing the leader. **Your computer then ranks level with other devices at the usual priority, 128.** It may lead them, a Dante AVIO included. Keep `--no-serve` if it must not.
- `receive` does not play a stream that names a PTP clock until it has locked to one. After 15 seconds without a lock it stops with an error.
- From 0.1.0-beta.10, `send` skips a packet that would leave more than 17 packet times late (17 ms at most). You may hear a gap. Without the switch it still sends it, up to 100 ms late.
- From 0.1.0-beta.10, a better leader is followed at once, even before it sends time. Until it does, there is no clock.
- From 0.1.0-beta.12, for PTP: when the leader goes, the next one has to prove itself again, so the change takes longer. **All clocks must announce at the same interval.** If the leader announces less often than yours expects, yours takes the lead and gives it back, again and again. A warning says when the intervals differ.
- From 0.1.0-beta.12, for ST 2110: a stream too large for the network, such as a VPN, is refused. Without the switch it is sent in pieces, with a warning. Many receivers ignore those.
- A flag that departs is refused. The message gives the setting that allows it. For example, `--stream-clock` needs `--conformance anyway,aes67=strict,aes67.no-ptp=on`.
- `anyway ptp sys` is refused in the same way.

At the start, one line says what is still different:

```
Conformance: anyway,aes67=strict · active: ... · residual: ...
```

`active` are departures still switched on, here from other standards. `residual` are those no switch can turn off yet.

It replaces `--aes67-defaults`, which still works and prints a warning.

## Our statements

We go through a standard requirement by requirement and publish each answer: a test or a measurement behind each yes, a reason behind each no. From 0.1.0-beta.10 there are seven.

**They are our own assessment.** No outside body has tested any of it. As delivered, without the switch:

| Standard | Yes | Partly | No | Not verified |
|---|---|---|---|---|
| [AES67-2023](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/aes67.md) | 95 | 4 | 19 | 2 |
| [SMPTE ST 2110-10:2022](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/st2110-10.md) | 36 | 6 | 6 | 0 |
| [SMPTE ST 2110-30:2025](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/st2110-30.md) | 29 | 5 | 0 | 0 |
| [SMPTE ST 2110-31:2022](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/st2110-31.md) | 29 | 4 | 0 | 0 |
| [SMPTE ST 2022-7:2019](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/st2022-7.md) | 3 | 5 | 1 | 0 |
| [IEEE 1588-2019 (PTP)](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/ptp.md) | 64 | 15 | 6 | 1 |
| [SMPTE ST 2059-2:2021, following](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/st2059-2.md) | 23 | 3 | 3 | 1 |

These are the statements' own figures, for 0.1.0-beta.16, counted again from the statements in the repository at that release (`docs/conformance`). Counted: the answers in each statement's own table of statements, the column "As delivered", and checked them against the "Answers, as delivered" line each statement carries. Both agree, and the figures are the same as for 0.1.0-beta.15. Points that do not apply, or are answered with information only, are left out.

**Together, the statements answer 360 points. 279 are met as delivered. The switch meets more; each statement says which.**

- The AES67 statement does not claim AES67's media profile (Annex A), the part with the clock's default values. Not even with the switch.
- One device has been tried: a Dante AVIO, at 48 kHz, 24 bit, 1 ms, 2 channels.
- They cover `send`, `receive` and `ptp`. They do not cover the sound cards, or playing without PTP.

In short, with the reasons: [Standards and departures](Standards-and-departures).
