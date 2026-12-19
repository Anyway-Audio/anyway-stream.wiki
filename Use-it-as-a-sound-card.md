# Use it as a sound card

Anyway Stream can show your computer a sound card whose channels are AES67 streams. Programs play to it, and the audio goes out on the network. Programs record from it, and the audio comes in from the network.

**The sound cards are alpha.** They are on their own track, separate from the library and the command, and change on their own schedule.

| | Status |
|---|---|
| Linux | A PipeWire card. First version, tried on one machine. |
| macOS | A Core Audio card. Single-user Macs only for now. |
| Windows | Not available. Planned. |

## Linux (PipeWire card)

### Build

Build from a clone. The prebuilt binaries and a plain `cargo install` have no card.

The card needs a build feature, and PipeWire 0.3.50 or later. The build stops with a plain message on an older PipeWire.

```
sudo dnf install pipewire-devel clang-devel
cargo build --release -p anyway-cli --features pipewire
sudo setcap cap_net_bind_service,cap_sys_nice+ep target/release/anyway
```

(Other distributions: use their names for the two development packages. Only Fedora has been tried, so those names are untested advice.)

### Send what programs play

```
anyway send --card
anyway send --card "Studio"
```

A card named "Anyway" (or your name) then appears as an output in programs and the desktop's sound settings. What is played to it goes out as an AES67 stream. The card runs at the network's rate, so nothing is resampled while PipeWire's graph runs at the stream's rate.

`--card-cycle-ms` (1 to 20, default 5) sets the length of each cycle. It is also the delay added. 1 ms leaves a program no room to wake late.

### Record a stream in programs

```
anyway receive "Mixer" --card
```

This makes a card that programs can record the stream from, clocked by the stream. The default name is `Anyway in`.

### Rates

The card asks PipeWire's graph for the stream's rate. PipeWire moves its graph only to a rate in `default.clock.allowed-rates`, and only with nothing else playing. Otherwise PipeWire resamples, and the status line says "resampled by PipeWire" instead of "native rate". See [Sample rates and formats](Sample-rates-and-formats).

### Not covered

The card has been tried on one machine. Capturing from a hardware input with `send --input` is a different path from the card, and the card's measurements do not cover it.

## macOS (Core Audio card)

The card is a Core Audio plug-in. `cargo install` does not provide it. Build and install it from a clone:

```
git clone https://github.com/Anyway-Audio/anyway-stream && cd anyway-stream
macos-driver/build.sh
sudo macos-driver/install.sh
```

Installing restarts Core Audio, so all sound stops for a moment. `sudo macos-driver/uninstall.sh` removes it. The card shows as "Anyway Card" in every program.

Then put streams on it:

```
anyway --interface 192.0.2.10 card --send "Anyway Mac@1-2" --receive "Mixer@3-4"
```

`NAME@CHANNELS` puts a received stream on input channels, or sends output channels as a stream. Both flags repeat. `--file` takes a TOML mapping file instead. The card follows the network's PTP clock, so nothing is resampled.

Notes from the docs:

- Single-user Macs only for now.
- Apple silicon has been tried. Intel Macs have never been run.
- Since the plug-in build of 2026-12-13 the card's clock runs with no program open, so the command locks a few seconds after it starts (5 s on a private PTP domain, 12 s on a Dante device's clock, as measured). With an older plug-in it locks only once a program uses the card, and says "waiting for a program to use the card": start the program, or reinstall the plug-in.
- `anyway card` serves PTP as the other commands do: whenever its clock is the best on the network, on a wired link only (0.1.0-beta.4 and later; before, only with `--grandmaster`). `--no-serve` only follows. It refuses `--ptp-profile st2059-2`.
- On the Wi-Fi network tried, the PTP lock was too noisy for the card to follow and sends stayed silent. Use a wired link.
- A send from the card goes on one network only, not two.

Full details: [macos-driver/docs/sound-card.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/macos-driver/docs/sound-card.md).

## Windows

Not supported. There is no usable sound card. The state, from [docs/platforms.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/platforms.md#windows):

- The library and command build and pass their tests on one Windows machine, on loopback only, and in CI. Nothing has run on a real Windows network.
- A kernel driver (`windows-driver/`) is at stage 1. It builds, and passed a first gate in a test-signed virtual machine. It is not signed for release and is not linked to the engine.
- It is tracked in [issue 25](https://github.com/Anyway-Audio/anyway-stream/issues/25). Windows support is needed for 1.0.

## Without a sound server

The Linux card goes through PipeWire. A card for programs that open ALSA directly, with no sound server, would need a kernel driver. The project's notes describe that as possible future work, and none has been started.

Draws on: [docs/sound-cards.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/sound-cards.md), [docs/platforms.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/platforms.md), [docs/linux-sound-card.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/linux-sound-card.md), [macos-driver/docs/sound-card.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/macos-driver/docs/sound-card.md), [docs/COMMAND.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/COMMAND.md), [windows-driver/README.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/windows-driver/README.md).
