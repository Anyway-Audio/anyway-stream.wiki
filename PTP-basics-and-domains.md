# PTP basics and domains

AES67 devices share one clock over the network. The protocol is PTP (IEEE 1588). Paradiso follows a PTP clock, and can serve one.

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
| `PTP grandmaster (this machine) ...` | This machine is serving time |

## Following, serving and `--no-serve`

By default, `ptp`, `receive` and `send` follow a master if they hear one. If they hear none for 6 seconds, they serve time as a **clock of last resort** (priority 255, which every configured device outranks), on a wired link only. They say so:

```
PTP: took over as grandmaster, serving its own time
```

When a real master appears, Paradiso follows it and yields.

On a network with other PTP gear (Dante, AES67 devices), pass `--no-serve`. Then Paradiso only follows. It never offers time.

| Flag | Effect |
|---|---|
| `--no-serve` | Follow only |
| `--grandmaster` | Serve at `--priority1` (default 254) when no better clock is heard. Conflicts with `--no-serve` |
| `--priority1 <N>` | Election priority, 0 to 255. Lower wins. Devices default to 128, so the default yields to any of them |
| `--domain <N>` | The PTP domain |
| `--ptp-profile aes67\|st2059-2` | The profile to follow by |
| `--ptp-on-link-only` | Hear PTP only from addresses on the interface's own subnets or link-local |
| `--free-run` (send only) | Send with no PTP at all |

Paradiso never serves PTP on Wi-Fi or on a link not known to be wired.

The command reference marks every flag that changes what Paradiso sends as PTP, because other machines act on it. Read it before running on a network that carries live audio, and use `--no-serve` there.

## Domains

- The default is domain 0.
- `receive` uses the domain written in the stream's description when it names one, not `--domain`.
- The ST 2059-2 profile defaults to domain 127. It follows only: `--grandmaster` is refused. It has been tried in simulation and on loopback against Paradiso's own clock. No ST 2059-2 grandmaster has been tried.

If the status says `PTP no master`:

1. **The domain.** A device on another domain is never heard. Check the device's setting and pass the same number.
2. **The firewall** drops PTP. Open UDP 319 and 320.
3. **Another network.** The device and this machine must be on the same network (VLAN). PTP here is multicast and is not routed.

## When no PTP is needed

- `receive --stream-clock` times a stream from its own packets and starts no PTP. For Wi-Fi.
- A stream whose description names no PTP clock, or whose media clock is the sender's own, starts no PTP either.
- `send --free-run` sends none.

## Trust

PTP has no authentication. A host on the network that forges a better master will be followed. Paradiso says when a master looks contested. Run it on a trusted network.

Draws on: [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md) ("What goes on the network, and PTP in particular"), [docs/TROUBLESHOOTING.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/TROUBLESHOOTING.md) ("PTP does not lock"), [README.md](https://github.com/TheChaseFiore/paradiso/blob/main/README.md) ("Trust and the network").
