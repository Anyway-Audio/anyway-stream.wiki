# Troubleshooting

Find your symptom. Fixes marked *(untried)* are reasoning, not something we have seen work.

## First: run `anyway doctor`

```
anyway doctor --interface 192.0.2.10
sudo ~/.local/bin/anyway doctor --interface 192.0.2.10 --long
```

The first takes 5 seconds. The second takes 130 and also hears the switch's IGMP querier. Each line is `OK`, `WARN`, `FAIL` or `SKIP`, with a one-line fix. It sends no PTP and changes no setting. What each check means: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#anyway-doctor).

## Find your symptom

| Symptom | Go to |
|---|---|
| `error: PTP needs UDP ports 319 and 320 ...` | [Permission](#permission-linux) |
| `Real-time scheduling was refused` | [Permission](#permission-linux) |
| `discover` lists nothing | [Nothing is found](#nothing-is-found) |
| A stream plays, then stops after about a minute | [It stops after a minute](#it-stops-after-a-minute) |
| `PTP no master`, or it never says `PTP locked` | [The clock does not lock](#the-clock-does-not-lock) |
| This computer leads the clock and should not | [The clock does not lock](#the-clock-does-not-lock) |
| After an update, a clock is refused, or two clocks lead | An old list of allowed leaders. [Make it again](PTP-basics-and-domains#new-clock-identities-from-010-beta9) |
| `... departs from ...`, and it stops | `--conformance` refuses that flag. [Keep to the standard](Keep-to-the-standard) |
| A link between sites does not connect, or drops out | [Links between sites](Links-between-sites#when-it-does-not-work) |
| `lost` or `late` climbs | [Lost or late packets](#lost-or-late-packets) |
| Crackles at a Dante device | [Crackles at a Dante device](#crackles-at-a-dante-device) |
| The sound goes away for seconds, then comes back | [The sound goes away](#the-sound-goes-away-for-seconds) |
| Everything I send falls silent for a second (Linux) | [All sends fall silent](#all-sends-fall-silent-for-a-second-linux) |
| It receives, but I hear nothing | [Silence](#silence) |
| `more than one stream is named like that` | Give the whole name, or `"NAME@192.0.2.20"` |
| A stream is marked `!` | [Receive a stream](Receive-a-stream#a-stream-marked-) |

## Permission (Linux)

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep ~/.local/bin/anyway
```

Give both in one line: a second `setcap` replaces the first. Run it again after every update.

## Nothing is found

1. **The interface.** Without `--interface`, `anyway` takes the first one it finds, which may be Wi-Fi or a VPN. `anyway interfaces` lists them. Name the wired one.
2. **Time.** Wait the full 35 seconds.
3. **The firewall.** See [Firewalls and switches](Firewalls-and-switches).
4. **The device.** A Dante device needs AES67 mode, a restart, and an AES67 multicast flow. See [Dante and other AES67 devices](Dante-and-other-AES67-devices).
5. **The network.** Both ends must be on the same VLAN.

## It stops after a minute

`pkt/s` falls to 0, `lost` stays at 0, and PTP stays locked. The switch has stopped sending the stream. Two causes:

- **Your firewall drops IGMP.** Let it in: [Firewalls and switches](Firewalls-and-switches).
- **The switch has IGMP snooping but no querier.** Turn on one querier, or turn snooping off. *(untried)*

## The clock does not lock

1. Same domain on both ends? The usual one is 0.
2. UDP 319 and 320 open?
3. Same network? PTP does not cross routers.
4. Older gear? Try `--ptp-minor-version 0`.

If this computer says `took over as grandmaster` and a device should lead, it cannot hear that device. The cause is almost always 1, 2 or 3. `--no-serve` stops it from leading meanwhile.

What the other clock lines mean: [PTP clocks, simply](PTP-basics-and-domains#alarms-and-what-to-do).

## Lost or late packets

- **On a wire:** run `doctor`. Look at link speed, duplex and Energy-Efficient Ethernet. Try another cable and port.
- **`late` climbs but `lost` is 0:** raise the delay, for example `--link-offset-ms 20`.
- **On Wi-Fi:** use 5 or 6 GHz and `--stream-clock`, and set the access point to send multicast to each client separately.

## Crackles at a Dante device

If `anyway send` says its packets leave on time, look at the PTP jitter it prints. Above about 10 µs on a wire, the switch is likely disturbing PTP. Turn on its AES67 or pro-AV profile. On one switch that cured it.

A busy computer, battery power and some USB adapters also add jitter.

## The sound goes away for seconds

**Update first.** A stream that was silent for more than 12.4 hours at 48 kHz (6.2 at 96, 3.1 at 192) and came back could stop all sound on that card for 2 to 5 seconds, once. In every version from 0.1.0-alpha.5 to 0.1.0-beta.11.

You can meet it if you leave `anyway` or its sound card running overnight, for a sender that is switched off. Anyway Route does not have this fault.

**Do you send from a sound card?** The status line counts the packets that went out `without audio`. From 0.1.0-beta.12 it counts every one. Before, some that went out silent after a stall were missing from the count.

## All sends fall silent for a second (Linux)

This is a fault in every version from 0.1.0-alpha.4 to 0.1.0-beta.12. **Update to 0.1.0-beta.13.**

You have it if all of this is so:

- The sender is a Linux computer, a Raspberry Pi included.
- It sends from a sound card that it opens directly.
- It may use real-time priority: it runs as root, or you gave it `cap_sys_nice` with the `setcap` line.
- It sends more than one stream. The more streams for each processor core, the more often it comes.

What you notice: every stream stops at the same moment, for about a second, and comes back by itself. The log says nothing. On a Raspberry Pi 5 with six streams it came about every five minutes.

## Silence

1. Does `peak` move? If it says `-inf` or stays very low, the sender sends silence.
2. If `peak` moves, the sound card is wrong. List outputs with `anyway devices`, then choose one with `--device`.
3. A `PTP locked` line missing? See above.

## The cable was pulled, or the computer slept

It should come back by itself. On one laptop with a hardware sender, both pulled cables, a power-cycled sender and a 71-second sleep all recovered with no restart. If yours does not, please report it.

## Still stuck

Open an issue: <https://github.com/Anyway-Audio/anyway-stream/issues/new/choose>. Paste what `doctor` says. First replace addresses, names and clock identities you want to keep private.

Longer explanations: [docs/TROUBLESHOOTING.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/TROUBLESHOOTING.md). Report security problems privately: [SECURITY.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/SECURITY.md).
