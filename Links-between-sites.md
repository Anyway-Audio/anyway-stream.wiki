# Links between sites

Send audio between two places: studio to studio, or home to studio. One way, or both ways at once. New in 0.1.0-beta.9.

> **The link does not encrypt your audio.** Only your VPN does that. Without an encrypting VPN, anyone along the way can listen in, and can put sound of their own into it.

A VPN is a private tunnel between computers over the internet. [Tailscale](https://tailscale.com) and [WireGuard](https://www.wireguard.com) are two, and both encrypt.

## You need

- Anyway Stream at both ends, the same version at both: 0.1.0-beta.16.
- A VPN that joins the two computers, and encrypts.
- UDP port 5010 open in the firewall of the listening computer, on the VPN only.
- For stereo at 24 bit: 2.7 Mbit/s each way, plus what the VPN adds.

## Start it

One end listens. The other end calls. Replace the words in capitals with the addresses the VPN gave the two computers. With Tailscale, `tailscale ip` prints a computer's own.

At site B:

```
anyway link listen --from SITE-A-VPN-ADDRESS --name "Site B" --input --play
```

At site A:

```
anyway link call SITE-B-VPN-ADDRESS --name "Site A" --input --play
```

`--input` sends the default input. `--play` plays what arrives. For a first try, use `--tone` in place of `--input`, and turn the speakers down. For one way only, leave `--input` out at the end that only listens.

For ten seconds the link measures the line, and is silent. Then a line like this appears each second:

```
Site B | 240 ms | Good | round trip 41 ms | lost 12, repaired 12, dropouts 0 | margin 171 ms | ...
```

| Word | Meaning |
|---|---|
| `240 ms` | The delay |
| `Good` | Nothing is wrong |
| `Repairing` | Packets were lost, and came back in time. You heard nothing |
| `Dropouts` | Some audio came too late, or never |
| `margin` | How much of the delay the latest packets left unused |

In a second window, `anyway link status` tells the last hour of each link, and what to do if something is wrong.

## The delay

| `--delay` | Use it for | On a home line (round trip 40 ms) |
|---|---|---|
| `short` | Talking. Expect some dropouts | About 100 ms |
| `normal` | The default. Programme | About 240 ms |
| `safe` | Transmitters, mobile lines | About 490 ms |
| `20` to `2000` | You choose, in ms. It never changes | |

Your sound cards add a little more. The delay is held. It grows only when it must, and does not shrink again. To measure afresh, stop the link and start it again.

This is too long for playing music together.

## Which addresses are allowed

The link refuses public addresses. It takes private ones (`10.x`, `172.16.x` to `172.31.x`, `192.168.x`), Tailscale's (`100.64.x` to `100.127.x`), and private IPv6 ones. Give addresses, not names.

**A private address does not mean a private path.** The link can check the address. It cannot see the way in between.

- **Never forward a port on your router to a link.**
- **Never give your router's address to `--from`.** On some routers all of the internet then seems to come from there, and would be let in.
- Some tunnels do not encrypt: GRE, IPIP, plain L2TP or VXLAN.
- A line between offices, or a hotel's or a venue's network, is shared. Run a VPN over it.

If you are not sure that the path is encrypted from end to end, treat it as public.

`--from` says who may call. Nobody else gets an answer. It is not a password: on a shared network a stranger can fake an address. Tailscale and WireGuard prevent that.

## When it does not work

| It says | Do this |
|---|---|
| `No answer...` | Start the other end. Check that both have the same version. Check `--from`, and UDP 5010 in the firewall |
| `... is not a private or VPN address` | Use the other end's address on the VPN |
| `Not enough bandwidth...` | The line is too small. Use `--channels 1`, `--encoding L16` or `--packet-time 4000`. It tries again by itself |
| `Nothing heard for N s` | The line is down. The link comes back by itself |
| `Dropout: ...` | Give a longer `--delay`. Look at the Wi-Fi |

## What has been tested

- **Inside one computer,** with made-up losses. An hour with 0.5 % of packets lost, at a round trip of 40 ms: no dropout. An hour with 1 % lost and a break of 150 ms every 30 seconds, on `safe`: no dropout.
- **Between a Mac and a Linux laptop over Tailscale:** 5 minutes, about 300,000 packets each way, none lost. One short dropout.

**Not tested:** two sites across the real internet, an hour between two computers, playing to a sound card over a link, and links on Windows. [Your report helps](Contributing-and-help-wanted).

## Known fault

On a long line (a round trip of more than about 50 ms), the sound may be lost one way for up to about 31 seconds when the path changes. This happens, for example, when a router maps a new port. 0.1.0-beta.15 has it too. It is to be mended in the next version.

## Good to know

- Each site keeps its own clock. PTP, stream announcements and control do not cross the link.
- This is not AES67 across the internet, and we do not call it that. It carries the same kind of audio.
- **Never point `anyway send` at a public address.** That stream is neither encrypted nor repaired. The command warns you.
- No VPN? A pair of SRT or RIST gateways can encrypt and repair a stream. The steps are in the reference.

The reference: [docs/linking-sites.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/linking-sites.md). Every flag: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#anyway-link).
