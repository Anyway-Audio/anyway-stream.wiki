# Firewalls and switches

This page is for every Anyway product.

## The ports

| Port | For | Who needs it |
|---|---|---|
| UDP 319, 320 | PTP, the clock | All |
| UDP 5004 | The audio. A stream can use another port | All |
| UDP 9875 | SAP, stream announcements | All |
| UDP 5353 | Multicast DNS: RAVENNA streams, engines, `.local` names | All |
| IGMP (a protocol, not a port) | Keeping multicast streams coming | All |
| UDP 5010 | A [link between sites](Links-between-sites), at the end that listens. Open it on the VPN only, **never** on your router | Anyway Stream |
| TCP 8080 | The routing page | Anyway Route |
| TCP 65000, 65001 | AES70 control | Anyway Route |
| TCP 3212 | NMOS, only with `--nmos` | Anyway Route |

**IGMP is the one people forget.** The switch asks "who still wants this stream?" If your firewall drops the question, the stream stops after about a minute.

## firewalld (Fedora, RHEL)

Anyway Route's one-line installer does this for you. The packages do not.

```
sudo firewall-cmd --permanent --add-port=319-320/udp --add-port=5004/udp --add-port=9875/udp
sudo firewall-cmd --permanent --add-service=mdns
sudo firewall-cmd --permanent --add-protocol=igmp
sudo firewall-cmd --permanent --add-port=8080/tcp --add-port=65000-65001/tcp    # Anyway Route
sudo firewall-cmd --reload
```

These go to the default zone. If the audio interface is in another zone, add `--zone=NAME`.

## ufw (Ubuntu, Debian)

```
sudo ufw allow 319:320/udp
sudo ufw allow 5004/udp
sudo ufw allow 9875/udp
sudo ufw allow 5353/udp
sudo ufw allow in proto igmp from any to 224.0.0.0/4
sudo ufw allow 8080/tcp            # Anyway Route
sudo ufw allow 65000:65001/tcp     # Anyway Route
```

ufw drops IGMP unless you add the `igmp` line. Anyway Route prints these lines when it is installed. Versions before 0.1.0-beta.5 left the `igmp` line out: if you set up ufw with one of those, add it. (Rules checked with ufw 0.36.2 on Ubuntu 24.04, in a container.)

## Mac

macOS asks when a program first needs the network. Click **Allow**. If the firewall is on, allow incoming connections too.

## The switch

A plain gigabit switch works for a small network. On a managed switch:

1. **AES67 or pro-AV profile:** if it has one, turn it on. On our switch it took a Dante receiver's peak latency from 20.6 ms with crackles to 1.3 ms and clean.
2. **IGMP snooping:** on, with exactly **one querier** on the audio network. With snooping and no querier, streams stop after a while. With no querier available, turn snooping off.
3. **Quality of service:** trust DSCP marks. Put 46 (PTP) in the highest queue and 34 (audio) in the next. AES67 devices use these marks by default, and Anyway Stream marks its packets this way.
4. **Energy-Efficient Ethernet ("green Ethernet"):** off on audio ports. It adds uneven delay.
5. **Speed:** gigabit, full duplex. One stereo 48 kHz stream takes about 3 Mbit/s.
6. **PTP-aware switches** (boundary or transparent clock) should help on bigger networks. We have not tested with one.

`sudo anyway doctor --interface 192.0.2.10 --long` listens long enough to hear an IGMP querier, and reports the marks on the PTP it hears.

## Wi-Fi

Listening works on 5 and 6 GHz if the access point sends multicast to each client separately. Do not send audio or carry the clock over Wi-Fi. The figures are in [Compatibility](Compatibility#networks).

## Protect the clock

- Keep audio on its own network or VLAN, away from guests.
- Do not route PTP (224.0.1.129, UDP 319 and 320) between sites. A [link](Links-between-sites) does not carry it.
- Where the switch can, let only the grandmaster's port offer time.
- Turn off ports nobody uses.

The full guide, with sources: [docs/network-guide.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/network-guide.md).
