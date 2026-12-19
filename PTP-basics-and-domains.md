# PTP basics and domains

AES67 devices share one clock over the network. The protocol is PTP (IEEE 1588). Anyway Stream follows a PTP clock, and can serve one.

## The short version

- One device on the network is the **grandmaster**. The others follow it.
- A **domain** is a number from 0 to 255. Devices only listen to PTP in their own domain. Domain 0 is where AES67 devices usually are.
- PTP uses UDP ports 319 (Sync, Delay_Req) and 320 (Announce, Follow_Up), on multicast group 224.0.1.129.
- A command that follows PTP sends Delay_Req to the master it follows.

## The status line

| Line | Meaning |
|---|---|
| `PTP no master` | No master heard on this domain |
| `PTP locking to ...` | A master is heard. Not enough measurements yet |
| `PTP locked ...` | Locked. Shows delay, jitter and drift |
| `PTP grandmaster (this machine) ... (v2.1)` | This machine is serving time |

Each line ends with whether this machine serves, and why not: for example `(following; serves if it becomes the best clock)`, `(following; not serving: --no-serve given)` or `(not serving: the interface is on Wi-Fi)`.

## Following, serving and `--no-serve`

By default, `ptp`, `receive`, `send` and `card` follow the best clock they hear and, on a wired link only, **serve time whenever their own clock is the best on the network**. They listen 6 seconds first. PTP's best master clock algorithm compares priority1 first, then the clock's quality, then priority2, then the identity.

Anyway Stream announces itself honestly as a computer's clock: priority1 250, priority2 128, clockClass 248 (no outside time reference) and accuracy unknown. So:

- a clock announcing priority1 249 or less leads, and Anyway Stream follows it. A Dante AVIO in AES67 mode announced 249 on the project's bench; a GPS-locked grandmaster left at the default 128 leads too;
- a device announcing 251 or more is led by a computer running Anyway Stream;
- at 250, quality, then priority2, then identity decide.

All of this is simulated in the library's tests; only the Dante AVIO has been measured, and no computer has served beside it on the bench yet. When this machine takes over it says `PTP: took over as grandmaster, serving its own time`; when a better clock appears it follows it and says `PTP: yielded to ...`. (From 0.1.0-alpha.5 to 0.1.0-beta.3 the commands served only as a clock of last resort, priority 255.)

On a network that carries live audio, read the command reference first, and pass `--no-serve` if you want this machine never to offer time.

| Flag | Effect |
|---|---|
| `--no-serve` | Follow only, never serve |
| `--grandmaster` | Serve at `--priority1` when no better clock is on the network, with an identity from the network card (the same each run). Conflicts with `--no-serve` |
| `--priority1 <N>` | Election priority, 0 to 255, with `--grandmaster`. Lower wins. Default 250, a computer's. 248 or less leads a Dante unit at 249; do that only on purpose |
| `--domain <N>` | The PTP domain |
| `--ptp-minor-version <0\|1>` | PTP 2.1 (IEEE 1588-2019) by default; 0 sends 2.0 for older gear that drops 2.1. Both are heard either way |
| `--ptp-profile aes67\|st2059-2` | The profile to follow by |
| `--ptp-on-link-only` | Hear PTP only from addresses on the interface's own subnets or link-local |
| `--free-run` (send only) | Send with no PTP at all |

Anyway Stream never serves PTP on Wi-Fi or on a link not known to be wired.

The command reference marks every flag that changes what Anyway Stream sends as PTP, because other machines act on it: [docs/COMMAND.md, "What goes on the network"](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#what-goes-on-the-network-and-ptp-in-particular), with a table of what each command does with and without a master.

## PTP version 2.1 and 2.0

Every PTP message is sent as version 2.1 (IEEE 1588-2019) by default, and each command says so as it starts. Messages of version 2.0 (IEEE 1588-2008) and 2.1 are both heard, and the best clock leads whatever its version. For older gear that drops 2.1, `--ptp-minor-version 0` sends 2.0. (In 0.1.0-beta.4, `card` still sent 2.0; on main it sends 2.1 like the others.) Details: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#ptp-version-21-and-20-for-older-gear).

## Domains

- The default is domain 0.
- `receive` uses the domain written in the stream's description when it names one, not `--domain`.
- The ST 2059-2 profile defaults to domain 127. It follows only: `--grandmaster` is refused. It has been tried in simulation and on loopback against Anyway Stream's own clock. No ST 2059-2 grandmaster has been tried. How it qualifies and drops a master: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#following-an-smpte-st-2059-2-grandmaster).

If the status says `PTP no master`:

1. **The domain.** A device on another domain is never heard. Check the device's setting and pass the same number.
2. **The firewall** drops PTP. Open UDP 319 and 320.
3. **Another network.** The device and this machine must be on the same network (VLAN). PTP here is multicast and is not routed.

## When no PTP is needed

- `receive --stream-clock` times a stream from its own packets and starts no PTP. For Wi-Fi.
- A stream whose description names no PTP clock, or whose media clock is the sender's own, starts no PTP either.
- `send --free-run` sends none.

## Trust

PTP has no authentication. A host on the network that forges a better master will be followed. Anyway Stream says when a master looks contested. Run it on a trusted network. What is bounded and what is not: [docs/trust-and-the-network.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/trust-and-the-network.md).

Draws on: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md) ("What goes on the network, and PTP in particular"), [docs/TROUBLESHOOTING.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/TROUBLESHOOTING.md) ("PTP does not lock"), [docs/trust-and-the-network.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/trust-and-the-network.md).
