# Keep to the standard: `--conformance`

Anyway departs from the standards in some places, on purpose. For example, a computer ranks itself behind real devices when a clock leader is chosen. Most people should leave that as it is.

If a plant, a test or a contract asks for the standard's own behaviour, use this switch. New in 0.1.0-beta.9.

## For AES67

```
anyway ptp --interface 192.0.2.10 --no-serve --conformance anyway,aes67=strict
```

It works the same with `send` and `receive`. Two parts, with a comma: `anyway` for everything else, `aes67=strict` for AES67. **`aes67=strict` alone is refused.**

For every standard at once: `--conformance strict`.

## What it does

- The clock uses AES67's own default values, and IEEE 1588's own rules for choosing the leader. **Your computer then ranks level with other devices at the usual priority, 128.** It may lead them, a Dante AVIO included. Keep `--no-serve` if it must not.
- `receive` does not play a stream that names a PTP clock until it has locked to one. After 15 seconds without a lock it stops with an error.
- A flag that departs is refused. The message gives the setting that allows it. For example, `--stream-clock` needs `--conformance anyway,aes67=strict,aes67.no-ptp=on`.
- `anyway ptp sys` is refused in the same way.

At the start, one line says what is still different:

```
Conformance: anyway,aes67=strict · active: ... · residual: ...
```

`active` are departures still switched on, here from other standards. `residual` are those no switch can turn off yet.

It replaces `--aes67-defaults`, which still works and prints a warning.

## Our statement for AES67

AES67 has a form in which a maker answers each requirement. We have filled it in for Anyway Stream 0.1.0-beta.9: [the AES67 statement](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/aes67.md).

**It is our own assessment.** No outside body has tested it. It says where we depart and what is still open:

| | As delivered | With `anyway,aes67=strict` |
|---|---|---|
| Departures | 16 | 8 |
| Requirements still open | 4 | 3 |

- It does not claim AES67's media profile (Annex A), the part with the clock's default values. Not even with the switch.
- One device has been tried against it: a Dante AVIO, at 48 kHz, 24 bit, 1 ms, 2 channels.
- It covers `send`, `receive` and `ptp`. It does not cover the sound cards, or playing without PTP.

There is no statement yet for IEEE 1588, ST 2110 or ST 2059-2. What we know of those: [the list by standard](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/conformance/README.md).

In short, with the reasons: [Standards and departures](Standards-and-departures).
