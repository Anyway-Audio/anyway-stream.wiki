# Redundant streams (ST 2022-7)

Send every packet twice, over two networks. The receiver plays whichever copy comes first. A failed cable, switch or network then costs no audio.

**Status:** sending and receiving are in the command and the library. All tests so far ran on one computer, Anyway to Anyway. Two real networks and other makers' gear are untried.

## You need

- Two network ports on each end, on **two separate** switches. Two cables to one switch protect only the cables.
- Different addresses on each network, for example `192.0.2.x` and `198.51.100.x`.

## Send

```
anyway send --interface 192.0.2.10 --secondary-interface 198.51.100.10 --name "Main mix"
```

- The first network also carries PTP.
- The second copy goes to its own group, on the same port. `--secondary-dest` and `--secondary-port` change that.
- The stream is announced once, with both copies in one description.
- If one network fails, only that copy stops. It comes back by itself.

## Receive

```
anyway --interface 192.0.2.20 receive "Main mix" --secondary-interface 198.51.100.20 --play
```

It says which copy is which. Each status line then ends like this:

```
| legs A 0 missed / B 0 missed | 0 filled in | protected
```

| Word | Meaning |
|---|---|
| `missed` | Packets that copy lost |
| `filled in` | Packets one copy saved for the other |
| `silent`, `never heard` | That network brings nothing |
| `disagrees` | That network brings a different stream. Check the cabling |
| `protected` | Both copies are good |
| `NOT protected` | One copy is gone. You hear audio, but a second fault will be heard |

| Flag | Use |
|---|---|
| `--redundancy-class b` | The two paths differ by up to 50 ms. The default, `a`, allows 10 ms |
| `--primary-only` | Take only the first copy |

## Try it on one computer

These two commands send both copies out of one port. That proves the receiver, and protects nothing.

```
anyway send --interface 192.0.2.10 --secondary-dest 239.69.99.99 --name "Test"
anyway --interface 192.0.2.10 receive "Test"
```

## Limits

- PTP runs on the first network only. If that network fails, the sender carries on by its own crystal until PTP is back.
- With `--stream-clock` there is one short gap if the faster copy fails.
- The sound cards take and send one copy only.
- Class C (450 ms) is refused.
- Both networks must be trusted. A bad sender on either one can take the stream over.

In Anyway Route: [Redundant routes](https://github.com/Anyway-Audio/anyway-route/wiki/Redundant-routes). Every rule: [docs/st2022-7.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/st2022-7.md).
