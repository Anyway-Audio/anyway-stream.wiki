# Use it as a sound card

Paradiso can show your computer a sound card whose channels are AES67 streams. Programs play to it, and the audio goes out on the network. Programs record from it, and the audio comes in from the network.

**The sound cards are alpha.** They are on their own track, separate from the library and the command, and change on their own schedule.

| | Status |
|---|---|
| Linux | A PipeWire card. First version, tried on one machine. |
| macOS | A Core Audio card. Single-user Macs only for now. |
| Windows | Not available. Planned. |

## Linux (PipeWire card)

### Build

Build from a clone. The command installed with `cargo install` has no card.

The card needs a build feature, and PipeWire 0.3.50 or later. The build stops with a plain message on an older PipeWire.

```
sudo dnf install pipewire-devel clang-devel
cargo build --release -p paradiso-cli --features pipewire
sudo setcap cap_net_bind_service,cap_sys_nice+ep target/release/paradiso
```

(Other distributions: use their names for the two development packages. Only Fedora has been tried, so those names are untested advice.)

### Send what programs play

```
paradiso send --card
paradiso send --card "Studio"
```

A card named "Paradiso" (or your name) then appears as an output in programs and the desktop's sound settings. What is played to it goes out as an AES67 stream. The card runs at the network's rate, so nothing is resampled while PipeWire's graph runs at the stream's rate.

`--card-cycle-ms` (1 to 20, default 5) sets the length of each cycle. It is also the delay added. 1 ms leaves a program no room to wake late.

### Record a stream in programs

```
paradiso receive "Mixer" --card
```

This makes a card that programs can record the stream from, clocked by the stream. The default name is `Paradiso in`.

### Rates

The card asks PipeWire's graph for the stream's rate. PipeWire moves its graph only to a rate in `default.clock.allowed-rates`, and only with nothing else playing. Otherwise PipeWire resamples, and the status line says "resampled by PipeWire" instead of "native rate". See [Sample rates and formats](Sample-rates-and-formats).

### Not covered

The card has been tried on one machine. Capturing from a hardware input with `send --input` is a different path from the card, and the card's measurements do not cover it.

## macOS (Core Audio card)

The card is a Core Audio plug-in. `cargo install` does not provide it. Build and install it from a clone:

```
git clone https://github.com/TheChaseFiore/paradiso && cd paradiso
macos-driver/build.sh
sudo macos-driver/install.sh
```

Installing restarts Core Audio, so all sound stops for a moment. `sudo macos-driver/uninstall.sh` removes it. The card shows as "Paradiso" in every program.

Then put streams on it:

```
paradiso --interface 192.0.2.10 card --send "Paradiso Mac@1-2" --receive "Mixer@3-4"
```

`NAME@CHANNELS` puts a received stream on input channels, or sends output channels as a stream. Both flags repeat. `--file` takes a TOML mapping file instead. The card follows the network's PTP clock, so nothing is resampled.

Notes from the docs:

- Single-user Macs only for now.
- Apple silicon has been tried. Intel Macs have never been run.
- With the plug-in the project tested, the command locks only once a program uses the card. It prints "settling on PTP", and after 10 seconds "waiting for a program to use the card". Newer plug-in builds are described as running the card's clock with no program open.
- `paradiso card` never serves PTP unless `--grandmaster` is given, and refuses `--no-serve`, `--ptp-minor-version 1` and `--ptp-profile st2059-2`.
- A send from the card goes on one network only, not two.

Full details: [macos-driver/docs/sound-card.md](https://github.com/TheChaseFiore/paradiso/blob/main/macos-driver/docs/sound-card.md).

## Windows

Not supported. There is no usable sound card. The state in the README:

- The library and command build and pass their tests on one Windows machine, on loopback only, and in CI. Nothing has run on a real Windows network.
- A kernel driver (`windows-driver/`) is at stage 1. It builds, and passed a first gate in a test-signed virtual machine. It is not signed for release and is not linked to the engine.
- It is tracked in [issue 25](https://github.com/TheChaseFiore/paradiso/issues/25). Windows support is needed for 1.0.

## Without a sound server

The Linux card goes through PipeWire. A card for programs that open ALSA directly, with no sound server, would need a kernel driver. The project's notes describe that as possible future work, and none has been started.

Draws on: [README.md](https://github.com/TheChaseFiore/paradiso/blob/main/README.md) ("Platforms", "Windows"), [docs/linux-sound-card.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/linux-sound-card.md), [macos-driver/docs/sound-card.md](https://github.com/TheChaseFiore/paradiso/blob/main/macos-driver/docs/sound-card.md), [docs/COMMAND.md](https://github.com/TheChaseFiore/paradiso/blob/main/docs/COMMAND.md), [windows-driver/README.md](https://github.com/TheChaseFiore/paradiso/blob/main/windows-driver/README.md).
