# ST 2022-7 redundancy

SMPTE ST 2022-7 sends every packet twice, on two separate networks. A receiver takes whichever copy arrives first. If one network fails, the audio goes on.

## Status

Read this first.

- **Sending** is built. **Receiving** is built in the library only. The command and the sound cards do not receive two legs yet.
- Everything is tested on loopback only, Anyway Stream to Anyway Stream. No hardware, no second network and no other maker's ST 2022-7 gear has been tried.
- Windows and macOS forms of the socket options that keep each leg on its own interface are built for but never run.
- 1.0 needs ST 2022-7. It is not finished.

## Send on two networks

```
anyway send --interface 192.0.2.10 --secondary-interface 198.51.100.10
```

Each packet is built once, and the same bytes go out on the first leg and then on the second. The stream is announced as one description with both legs (`a=group:DUP`, ST 2110-10 clause 8.5). The second leg goes to `--secondary-dest` (default: a 239.69.x.y group made from its own address) on `--secondary-port` (default: `--port`).

Rules:

- Legs that are alike in both source address and destination are refused (ST 2110-10 clause 8.5).
- Both legs go to multicast groups, or both to unicast addresses. One of each is refused.
- If one leg's sends fail or its interface goes away, that leg alone is held and opened again. The other keeps sending.
- PTP runs on `--interface` (the first leg) only. There is no flag to choose another.

For a test, you can send both copies out of one interface:

```
anyway send --interface 192.0.2.10 --secondary-dest 239.69.99.99
```

That protects against nothing but a lost packet on one network. It is meant for testing a receiver.

## Receive two legs (library only)

`ReceiveSession::start_redundant` receives one stream on two to four legs and plays each packet from whichever leg brings it first (ST 2022-7 clause 7 and Annex A). Class A (default, 10 ms difference allowed) and Class B (50 ms) are built. Class C is refused.

Not in the command: `anyway receive` reads only the first section of the description, so it takes the first leg.

Every limit, for sending and receiving, is in [docs/st2022-7.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/st2022-7.md).

Draws on: [docs/st2022-7.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/st2022-7.md), [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md), [docs/stability.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/stability.md).
