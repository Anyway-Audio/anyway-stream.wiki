# Troubleshooting

Every fix here comes from the repository's troubleshooting guide, which was written from a small test setup. A fix marked "not tried" in the guide is reasoning only. If nothing helps, open an issue with the bug report form and say which section you tried.

## First: run `anyway doctor`

```
anyway doctor --interface 192.0.2.10
sudo anyway doctor --interface 192.0.2.10 --long
```

In 0.1.0-beta.4 and later, `doctor` checks most of what this page covers in one go (wired or Wi-Fi, link speed and duplex, Energy-Efficient Ethernet, multicast, PTP clocks on every domain, duplicate clock identities, and with `sudo ... --long` an IGMP querier) and prints a one-line fix for each problem it finds. It sends no PTP and changes no setting. Paste its output into any report. What each check means: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#anyway-doctor).

## Which interface?

Without `--interface`, Anyway Stream takes the first interface with an IPv4 address and prints:

```
Using interface {name} ({address}); choose another with --interface
```

If that is not the interface on the audio network (Wi-Fi next to a wired adapter, a VPN, a container bridge), nothing else will work. `anyway interfaces` lists the choices. Pass the address: `--interface 192.0.2.10`.

## Linux: permission for PTP's ports

```
error: PTP needs UDP ports 319 and 320, and this system refused port 319 ...
```

Give the program both permissions in one command:

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep target/release/anyway
```

A rebuild or reinstall removes them. A second `setcap` replaces the first rather than adding to it. macOS does not ask for this.

## Real-time scheduling refused

You may see `Real-time scheduling was refused; packet timing will be looser.` The command carries on, but timing under load suffers. On Linux the fix is `cap_sys_nice`, given with the same `setcap` line.

## "No audio" checklist

1. Right interface? (See above.)
2. Is the device in AES67 mode, and was it **restarted** afterwards?
3. Did you create a multicast flow for the stream? A Dante device announces a stream only once a multicast flow exists.
4. Does `anyway discover --interface ADDR` list the stream? Wait the whole 35 seconds.
5. Is the firewall open? (Next section.)
6. Is the status line `PTP locked`? If not, see [PTP basics and domains](PTP-basics-and-domains).
7. Does `pkt/s` read 1000 for 1 ms packets? If it reads 0, see "starts, then stops" below.
8. Do `lost` and `late` stay at 0 on a wired link? If not, check the switch.
9. Is the sound output the right one? `anyway devices` lists them, and `--device` picks one.
10. Is the stream marked `!` in `discover`? (See below.)

## Nothing is found

`discover` listens for 35 seconds (`--seconds` changes it) and prints:

```
+ {stream}  from {address}
- "{name}" withdrawn
! {stream left out}  from {address}
```

`receive "name"` ends with `error: no stream named like "{name}" was found; heard: [...]` if nothing matches.

If nothing is heard:

1. **The interface.** See above.
2. **The firewall.** On Fedora Workstation the default zone opens UDP 1025 and up, so only PTP needs opening. Stricter zones need more. For a test session, on the wired interface's zone:

```
sudo firewall-cmd --add-port=319-320/udp     # PTP
sudo firewall-cmd --add-port=9875/udp        # SAP
sudo firewall-cmd --add-port=5004/udp        # the audio
sudo firewall-cmd --add-port=5353/udp        # multicast DNS (RAVENNA browsing)
sudo firewall-cmd --add-protocol=igmp        # or a stream stops after about a minute
```

Without `--permanent` these last until the firewall reloads or the machine restarts. Other firewalls need the same ports and IGMP.

3. **The device is not in AES67 mode.** A Dante device announces AES67 streams over SAP only when AES67 mode is on in Dante Controller, and only for streams made as AES67 (multicast).
4. **RAVENNA devices** are found over multicast DNS, which needs UDP 5353. If the command prints `Not looking for RAVENNA sessions: {error}`, another program may hold the port. SAP streams are still found. Without multicast at all, use `--dns-domain`, `--rtsp` or `--sdp` (see [Receive a stream](Receive-a-stream)). No RAVENNA device has been tried yet.
5. **The switch.** See the next section.

## A stream starts, then stops after about a minute

The status line shows `0 pkt/s`, PTP stays locked, and nothing counts as lost. The network is cutting off multicast. Two causes:

- **The machine's firewall drops IGMP.** The switch or router asks who still wants each multicast group. If the machine never answers, the network stops sending. Fix on Fedora: `sudo firewall-cmd --add-protocol=igmp`.
- **IGMP snooping with no querier.** A switch that snoops IGMP sends a group only to ports that asked for it. With snooping on and no querier on the network, memberships lapse. Turn on a querier (a router, or a switch set to be one), or turn snooping off. This fix is the guide's reasoning and was not tried.

## PTP does not lock

See [PTP basics and domains](PTP-basics-and-domains): no master heard (domain, firewall, another network), this machine took over when you expected it to follow (add `--no-serve`), or a master that announces but sends no Sync.

## Late or lost packets on Wi-Fi

Receiving over Wi-Fi works only for listening or measuring, and only with the stream timed from its own packets:

```
anyway receive "name" --interface 192.0.2.30 --stream-clock --play
```

The status line then reads `stream-timed`. Use the 5 or 6 GHz band. If the access point can send multicast to each client separately, turn that on. The delay rises when packets run late, and says so. Lost audio is faded at its edges and counted.

Over Wi-Fi, Anyway Stream never serves PTP, and a stream sent over Wi-Fi reaches a Dante receiver in pieces. Send from a wired interface.

## A stream marked "!" in discover

It is listed so you know it is there, but not received. The reason follows the `!`:

- **Protected (SRTP).** Its audio is encrypted. Anyway Stream cannot decrypt it, and refuses it rather than play noise. Turn the sender's encryption off.
- **Over a limit:** a sample rate above 384 kHz, or a receive buffer that would pass 64 MiB.
- **A transport profile or encoding this build cannot read.**

## More than one stream with that name

```
error: more than one stream is named like that: ...
```

Give the whole name as `discover` prints it, or `NAME@ADDRESS`: `anyway receive "Mix@192.0.2.20"`.

## Crunchy or stuttering audio at a Dante device

If a Dante device plays your stream with crackles, while `send` reports its packets on time and PTP locked, but the PTP jitter is high on a wired link, the switch may be interfering with PTP. If the switch has an AES67 or pro-AV profile, turn it on. The guide records a clear improvement in one test with one maker's switch. A USB network adapter, a loaded machine and battery power can also add jitter, so measure on an idle machine on mains power.

## The network interface went away, or the machine slept

The library is built to notice both and recover without a restart. A receive holds its playout (the silence is counted as the sleep's, or as the interface being away, not as lost), joins the stream again once the interface's address is back, and plays a sender that comes back. A sleep discards stale PTP messages and relocks. Most of this is tested in simulation and on loopback. On hardware, one run of 2026-12-16 (an x86-64 laptop with a USB network adapter, a hardware sender) recovered from our cable pulled, the sender's cable pulled, the sender power-cycled and a 71 s suspend, with no restart of the command and no packet lost, playing again 1.3 to 1.6 s after the sender's new description ([docs/hardware-results.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/hardware-results.md#measured)). How each case works and its known limits: [docs/how-it-works.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/how-it-works.md#when-the-machine-sleeps). Reports of either happening during a run are welcome.

## Dante specifics

- Turn AES67 mode on in Dante Controller, **and restart the device**.
- A device announces a stream only once a multicast flow is created for it.
- AES67 mode on Dante devices is multicast only, so unicast cannot be tried with them.
- On a Mac with both Wi-Fi and a wired adapter up, Dante Controller may listen on Wi-Fi only and miss Anyway Stream's announcements. Put it on the wired interface.
- A managed switch with an AES67 or pro-AV profile: turn it on.

## Still stuck

Open an issue with the bug report form: <https://github.com/Anyway-Audio/anyway-stream/issues/new/choose>. It asks for the version, the system, the network, the command and its closing lines. Replace addresses, host names and clock identities you want to keep private before you paste. Security problems go privately: see [SECURITY.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/SECURITY.md).

Draws on: [docs/TROUBLESHOOTING.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/TROUBLESHOOTING.md), [docs/first-hour.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/first-hour.md).
