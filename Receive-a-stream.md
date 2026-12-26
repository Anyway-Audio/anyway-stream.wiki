# Receive a stream

`anyway receive` takes one stream, says how healthy it is, and can play it or record it.

## Pick the stream

```
anyway discover --interface 192.0.2.10
anyway receive "Mixer" --interface 192.0.2.10 --no-serve --play
```

Part of the name is enough. If it fits more than one stream, `anyway` lists them and stops. Then give the whole name, or the name and the sender: `"Mixer@192.0.2.20"`.

## Play or record

| I want to | Add |
|---|---|
| Play on the default output | `--play` |
| Play on another output | `--device "part of its name"` (`anyway devices` lists them) |
| Record | `--wav out.wav` (24-bit; `--record-format f32` for 32-bit float) |
| Stop after a time | `--seconds 60` |

A recording stops at 4 GiB, the most a WAV file holds.

## Over Wi-Fi

```
anyway receive "Mixer" --interface 192.0.2.30 --stream-clock --play
```

`--stream-clock` times the stream from its own packets. It plays with a steady delay, but not in step with wired devices. Use 5 or 6 GHz.

From 0.1.0-beta.9 it keeps its place when the network's path changes, for example when you walk to another access point. Before, it started over, with a jump. If the path gets shorter, the delay stays as it was: start the command again for the shorter one.

## When the network carries no announcements

```
anyway receive --sdp stream.sdp
anyway receive --rtsp rtsp://192.0.2.20/by-name/Mix
anyway receive "Mix" --dns-domain audio.example.com
```

From a file, from the device, or from a DNS server.

### If you use `--dns-domain`

> **Security: update to 0.1.0-beta.12.** Up to 0.1.0-beta.10, somebody on the network could forge the DNS server's answers, and put streams of their own in your list. Only `--dns-domain` has this fault, since 0.1.0-alpha.4. If you cannot update, do not use it on a network you do not trust.
>
> **Still open:** whoever can read the questions on their way can still forge the answers.

**Do you serve sessions with dnsmasq?** Before 0.1.0-beta.12, those written into its own settings were not found. If you cannot update, add the line `local-ttl=60` to its configuration and restart it.

From 0.1.0-beta.12 it also says when it cannot reach the server. It goes on asking, so a computer that starts before its network finds its streams later.

## The delay

`--link-offset-ms` sets the delay from a sample's time stamp to its playout: 0 to 2000, 10 by default. When playing, it is what the sound card needs plus 10 ms. Raise it if `late` climbs. What the whole delay is made of: [Delay](Where-the-delay-comes-from).

## A stream marked `!`

| Reason | What to do |
|---|---|
| Protected (SRTP) | Turn encryption off at the sender |
| Over a limit: above 384 kHz, or too many channels | Lower it at the sender |
| An encoding this version cannot read | Use L24 or L16 |

Two copies of one stream: [Redundant streams](ST-2022-7-redundancy). Every flag: [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md#anyway-receive-stream).
