# PTP clocks, simply

Every AES67 device on a network must agree on the time. PTP (IEEE 1588) is how they do it. If the clock is wrong, audio clicks, drops or stays silent.

This page explains the clock for every Anyway product.

> **Updating to 0.1.0-beta.9 or later, and you keep a list of allowed clock leaders?** The list must be made again. [How, step by step](#new-clock-identities-from-010-beta9).

## Leaders and followers

- One clock **leads**. PTP calls it the grandmaster.
- All the others **follow** it.
- Nobody has to choose. Each clock says how good it is, and the best one leads. If it goes away, the next best takes over.
- One leader is right. Two leaders at once means some devices cannot hear each other. That is a fault.

**How "best" is decided.** Clocks compare these in order, and the lower number wins:

1. **priority1**: a number a person can set, 0 to 255.
2. **Quality**: what the clock says of its time. GPS-locked beats free-running.
3. **priority2**, then the clock's identity as the tie-break.

What clocks usually announce:

| Clock | priority1 |
|---|---|
| Anyway Route, pinned primary | 1 |
| Anyway Route, pinned backup | 2 |
| Most grandmasters, left at the default | 128 |
| A Dante AVIO in AES67 mode, as we measured it | 249 |
| A computer running Anyway | 250 |

So a computer running Anyway follows a Dante device or a grandmaster. It leads only when nothing better is there.

An Anyway clock always states its true quality. A computer with no outside time says so (clockClass 248, accuracy unknown).

## Domains

A domain is a number, 0 to 127. Devices hear only their own domain. AES67 devices are normally on **0**. SMPTE ST 2059-2 plants normally use **127**.

If nothing locks, check first that every device is on the same domain.

## Serving, or only following

On a **wired** link, `ptp`, `receive`, `send` and `card` lead when their clock is the best they hear. They listen for 6 seconds first. On Wi-Fi they never lead.

| Flag | What it does |
|---|---|
| `--no-serve` | Only follow. The safe choice on a network with live audio |
| `--domain N` | Use another domain |
| `--grandmaster --priority1 N` | Lead at the priority you give, unless a better clock is there. 248 or less leads a Dante AVIO, so do it only on purpose |
| `--ptp-minor-version 0` | Send PTP 2.0, for older gear that ignores 2.1 |
| `--ptp-profile st2059-2` | Follow an ST 2059-2 grandmaster, in domain 127. It never leads |
| `--conformance aes67=strict` | Keep to AES67's own values and rules. See [Keep to the standard](Keep-to-the-standard). It replaces `--aes67-defaults` |
| `--ptp-profile 1588-e2e` or `1588-p2p` | Use IEEE 1588's own default values. **From 0.1.0-beta.12, with `--grandmaster`, it announces 128, not 250, and so leads a Dante AVIO** |
| `--priority2 N` | The second priority, 0 to 255. 128 if you leave it out. From 0.1.0-beta.12 |
| `--ptp-delay-mechanism p2p` | Measure the path between neighbours, for a network whose switches ask for it. Every device on the link must do the same |
| `--ptp-on-link-only` | Listen only to clocks on this subnet |
| `--ptp-max-step MS` | Do not follow a sudden jump of the leader's time larger than this |
| `--ptp-hardware-timestamps off` | Do not use the network card's own time stamps (Linux) |

On Linux, a network card with a PTP clock stamps the messages itself where the system allows it. That is more exact: on one Raspberry Pi 5 the median offset was 92 ns, against 227 ns without it.

`receive` uses the domain written in the stream's description, not `--domain`.

Measuring between neighbours (`p2p`), and the two `1588` profiles, are new in 0.1.0-beta.9. They were tested inside one computer, against linuxptp's `ptp4l` too. Not yet on a real network.

## Look at the clock

```
anyway ptp --interface 192.0.2.10 --no-serve --seconds 60
anyway ptp query --interface 192.0.2.10
```

The first follows for a minute and prints the state each second. The second asks every clock what it is, and changes nothing.

| It says | It means | Do this |
|---|---|---|
| `PTP no master` | No leader heard in this domain | Check the domain, then the firewall, then that both are on one network |
| `PTP locking to ...` | A leader is heard; not enough measurements yet | Wait. Up to about 9 seconds |
| `PTP locked ...` | Good | Nothing |
| `PTP grandmaster (this machine)` | This computer leads | Fine if there is no other clock. If there should be one, this computer cannot hear it: check the firewall |

## New clock identities from 0.1.0-beta.9

Every PTP clock has a name of eight bytes, its **clock identity**. **From 0.1.0-beta.9, every clock that Anyway Stream runs has a new one.** The old one was the network card's address with `FF-FE` in the middle. The new one begins with `3A-A3-F8`, and does not show the card's address.

**Most people need to do nothing.** Clocks find each other as before.

**You must act if you keep a list of clocks that may lead.** An old list names old identities. It refuses the very clock it was made to allow. That clock's followers then have no leader, or a second clock starts to lead.

Where such a list, or a kept identity, can be:

| Place | What happens |
|---|---|
| Your own program, with `PtpConfig::allowed_grandmasters` | It refuses the upgraded clock |
| `--ptp-allowed-grandmaster` of `anyway ptp sys` | The same |
| Anyway Route's page, **Trust leaders** | An alarm, "Unknown leader". The audio goes on |
| A switch, a monitoring tool, another maker's device | See its manual |
| A stream's description that you saved as a file | It names the old clock. Save it again |

**Do it in this order,** at a quiet moment:

1. **Turn the lists off,** everywhere. Until step 5, any clock can lead, so keep strangers off the network.
2. **Upgrade the clocks.** On Linux, run the `setcap` line again: [Getting started](Getting-started#2-linux-only-permission-and-firewall).
3. **Start the programs you normally run.** Two Anyway programs on one computer have two identities, and another port or domain has another one too.
4. **Read the new identities,** from any computer on the network:

   ```
   anyway ptp query default --interface 192.0.2.10
   ```

   Every clock that answers is listed with its address and its `clockIdentity`. Add `--domain N` if your domain is not 0. Leave out clocks with `slaveOnly true`: they never lead, and may have a new identity at each start.
5. **Make the lists again** with the new identities, and turn them on. Other makers' clocks keep theirs.
6. **Check.** This names the leader that is followed:

   ```
   anyway ptp --interface 192.0.2.10 --no-serve --seconds 20
   ```

The identity stays the same after a restart. In a container it may not: give one with `--clock-id`.

**Anyway Route has a new identity from 0.1.0-beta.5.** Up to 0.1.0-beta.3 it had the old one. So do this again when you update its computers. Its own page knows them and raises no alarm. A clock set up with Anyway Clock keeps its identity: linuxptp runs it.

(0.1.0-beta.8 was never released. If you see its tag, take the newest release.)

## Alarms, and what to do

`anyway` prints these as lines. Anyway Route shows its own alerts on its page: see [Clocks and alarms](https://github.com/Anyway-Audio/anyway-route/wiki/Clocks-and-alarms).

| Line | What happened | What to do |
|---|---|---|
| `took over as grandmaster` | No better clock was heard, so this computer leads | If a device should lead, open UDP 319 and 320 and check the domain |
| `yielded to ...` | A better clock appeared, and is followed | Nothing |
| `lost grandmaster`, `lock lost` | The leader went quiet | Check its cable and power. Another clock takes over in some seconds |
| `announces but sends no Sync` | The leader says it is there but gives no time | Restart it, or look at the switch between you |
| `time stepped by ...` | The leader's time jumped | Once, after a device restarts, is normal. Repeated steps: find out why the leader changes |
| `the path delay ... went from ... to ...` | The network path changed | Check for a new switch, a loop, or a link that changed speed |
| `another host seems to be sending Syncs as master ...` | Two devices use one clock identity | Look for a device that pretends to be the leader, or two with the same `--clock-id` |
| `Sync failure: the sender's clock runs ...` | A stream's sender is not on your clock | The sender follows a different leader. Fix that; playback goes on by the stream's own timing |

## When PTP is not used

- `anyway receive --stream-clock` times a stream from its own packets. Use it on Wi-Fi. It plays steadily, but not in step with other devices.
- `anyway send --free-run` sends on this computer's own clock. For tests only.

## Trust

PTP has no passwords. A device that claims to be a better clock is followed. A list of allowed leaders helps against a wrong clock, not against one that copies a listed identity. Keep the audio network closed, and see [Firewalls and switches](Firewalls-and-switches#protect-the-clock).

The full rules: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#what-goes-on-the-network-and-ptp-in-particular). For a clock with GPS: [Anyway Clock](https://github.com/Anyway-Audio/anyway-clock/wiki). To set a computer's time of day from PTP: [Clock tools](Clock-tools-on-Linux).
