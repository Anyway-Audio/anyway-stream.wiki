# Use the crates

For Rust programmers. Every example here was compiled against `anyway-stream` 0.1.0-beta.16 with the Anyway Base crates at 0.1.0-beta.15.

| Crate | Use it to | No standard library? |
|---|---|---|
| [`anyway-stream`](https://docs.rs/anyway-stream/0.1.0-beta.16) | Find, receive and send streams; run a PTP clock | No |
| [`anyway-stream-audio`](https://docs.rs/anyway-stream-audio/0.1.0-beta.16) | Play and capture on sound devices | No |
| [`anyway-stream-proto`](https://docs.rs/anyway-stream-proto/0.1.0-beta.15) | Read and write RTP, SDP, SAP and PTP messages | Yes, with `alloc` |
| [`anyway-ptp-servo`](https://docs.rs/anyway-ptp-servo/0.1.0-beta.15) | Steer a clock from measured offsets | Yes |
| [`anyway-dns`](https://docs.rs/anyway-dns/0.1.0-beta.15) | Multicast DNS and DNS-SD | Yes, with `alloc` |
| [`anyway-card-bridge`](https://docs.rs/anyway-card-bridge/0.1.0-beta.16) | Join a sound card to streams | No |

Rust 1.95 or later. On Linux, `anyway-stream-audio` needs the ALSA development files.

## Add them

Name the exact version. Cargo does not pick a pre-release by itself, and any beta may change the API.

```
cargo add anyway-stream@=0.1.0-beta.16
```

`anyway-stream-proto`, `anyway-ptp-servo` and `anyway-dns` live in [Anyway Base](https://github.com/Anyway-Audio/anyway-base/wiki), which every Anyway product shares. Do not pin these with `=`: name a version, and let cargo take a later one. Anyway Stream 0.1.0-beta.16 asks for 0.1.0-beta.12 or later of them, and was built and tested with 0.1.0-beta.15.

```
cargo add anyway-stream-proto@0.1.0-beta.15
```

**Coming from 0.1.0-beta.7?** A `match` on `phc_tools::ServoKind` needs a `_` arm, `phc_tools::make_servo` takes an oscillator, and `phc_tools::sys::Method` has a new variant. If your program sets `PtpConfig::allowed_grandmasters`, [make that list again](PTP-basics-and-domains#new-clock-identities-from-010-beta9), and show the user what `PtpService::allow_list_warning` says. The rest: [CHANGELOG](https://github.com/Anyway-Audio/anyway-stream/blob/main/CHANGELOG.md).

`anyway-stream-proto` and `anyway-dns` are frozen: no breaking change is planned before 1.0. The rest may still change. See [docs/stability.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/stability.md).

## New in 0.1.0-beta.16

Nothing breaks (`cargo semver-checks`: no break found). Update from 0.1.0-beta.15 as it is.

- **A stream that plays goes on playing until the one that replaces it is there.** A stream added to an output no longer cuts off what plays while its own audio is not there yet, and a stream that is already being received sounds in the next block.
- **Does your program take a young feed for one not heard?** Ask `PlayerStats::start()` instead. Anyway Route needs its next version for this.
- **A computer in two networks** hears only the network it listens in (Linux), and **a moved or replugged network port is followed**: a receive or a PTP clock goes on within about a second.

## In 0.1.0-beta.15

Nothing breaks. Update from 0.1.0-beta.14 as it is.

- **A list of sound outputs, and opening one by its ID.** In `anyway-stream-audio`: `outputs()` gives each output's ID, name, channels and rate, `default_output()` the ID of the one the system uses, and `Output::open_id()` opens one by its ID. What you open so stays on that device, and when it is unplugged it is silent. With ALSA on Linux there is no such ID: `outputs()` lists nothing and `open_id()` refuses. On a Mac only the listing was tried, on Windows nothing yet.
- **`CaptureReader::stamp_counts()`** says how many late stamps of a sound input were not believed.
- **`SendSession::withdraw_all`** withdraws many streams at once.
- **`anyway receive NAME`** plays only the sender that the stream's description names.

## In 0.1.0-beta.14

Nothing breaks. Update from 0.1.0-beta.13 as it is.

- **Who announced a stream** is told now: [below](#who-announced-this-stream). A device that announces from two addresses, or a gateway, has another key than before.
- **`ReceiveCounts::misframed`** counts packets that do not fit the description. They are played as silence. If it goes up, the sender has changed its format: read the description again.
- **`SendConfig::numbered`** numbers the packets from the clock, so that several computers can send the very same stream.
- **`RelayControl::leave_out_holes`** makes a relay leave out what it does not have, instead of sending silence.

## New in 0.1.0-beta.12

- **Sound passed on.** The module `relay` sends up to 8 channels of streams you receive on in a stream of your own, unchanged and a fixed time later. Both must be at 48 kHz and follow the same PTP clock. Tested inside one computer only. No command uses it yet.
- **Only the channels you use.** `ReceiveOptions::used` and `ReceiveSession::use_channels`: the others take no memory. Without them, every channel is kept, as before.
- **One break:** `log_min_pdelay_req_interval` of `PtpConfig` and `ClockConfig` is an `Option<i8>`. Write `Some(-3)` for `-3`.
- **Faster playing,** measured for the mixer alone (48 kHz, blocks of 10 ms, 31 stereo streams to 32 outputs): 2.43 ms of each block on a Raspberry Pi 5, 6.21 ms before. A Mac is not measured yet.

## Find streams

```rust
use std::{net::Ipv4Addr, thread::sleep, time::{Duration, Instant}};
use anyway_stream::browse::{Browser, Lookup, StreamEvent};

fn main() -> std::io::Result<()> {
    let interface = Ipv4Addr::new(192, 0, 2, 10); // your wired interface
    let mut browser = Browser::start(interface, &Lookup::Multicast)?;
    let mut events = Vec::new();
    let end = Instant::now() + Duration::from_secs(35);
    while Instant::now() < end {
        browser.poll(&mut events)?;
        for event in events.drain(..) {
            if let StreamEvent::Found { stream, from, .. } = event {
                println!("{} from {from}", stream.name);
            }
        }
        sleep(Duration::from_millis(50));
    }
    Ok(())
}
```

## Who announced this stream?

Since 0.1.0-beta.14. Any computer can announce a stream in the name of another. A gateway does so rightly, a stranger does not. The library keeps the two apart, and your program decides:

```rust
use std::{net::Ipv4Addr, thread::sleep, time::Duration};
use anyway_stream::browse::{Browser, Lookup, StreamEvent};

fn main() -> std::io::Result<()> {
    let interface = Ipv4Addr::new(192, 0, 2, 10); // your wired interface
    let mut browser = Browser::start(interface, &Lookup::Multicast)?;
    let mut events = Vec::new();
    loop {
        browser.poll(&mut events)?;
        for event in events.drain(..) {
            match event {
                // The key is SessionKey::SapBy.
                StreamEvent::Found { stream, from, key, .. } => match key.announced_by_another() {
                    Some(sender) => println!("{} from {from}, announced by {sender}", stream.name),
                    None => println!("{} from {from}", stream.name),
                },
                // Somebody else says that it is over. It is still there.
                StreamEvent::WithdrawnByAnother { name, sender, .. } => {
                    println!("{sender} says that {name} is gone");
                    // Do you believe it? Then: browser.forget(&key);
                }
                _ => {}
            }
        }
        sleep(Duration::from_millis(50));
    }
}
```

- **Show who announced it,** beside the device's own entry and not in its place.
- **Let it change or end nothing that plays,** unless a person has allowed that sender.
- **Do you read SAP from a socket of your own?** Call `Directory::handle_packet_from`, with the sender's address. `handle_packet` still works, but it cannot tell who sent it.

It is no proof: a computer on the same network can forge the address it sends from.

## Receive a stream and count its packets

```rust
use std::{net::Ipv4Addr, thread::sleep, time::Duration};
use anyway_stream::browse::{Browser, Lookup};
use anyway_stream::receive_session::{ReceiveOptions, ReceiveSession};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let interface = Ipv4Addr::new(192, 0, 2, 10); // your wired interface
    let mut browser = Browser::start(interface, &Lookup::Multicast)?;
    let mut events = Vec::new();
    let stream = loop {
        browser.poll(&mut events)?;
        events.clear();
        if let Some(stream) = browser.find("My Tone") {
            break stream;
        }
        sleep(Duration::from_millis(50));
    };
    // Timed from its own packets, so no PTP clock is needed.
    let mut options = ReceiveOptions::default();
    options.stream_clock = true;
    let mut session = ReceiveSession::start(interface, &stream, None, options)?;
    for _ in 0..5 {
        sleep(Duration::from_secs(1));
        let counts = session.counts();
        println!("{} received, {} lost, {} late", counts.packets, counts.lost, counts.late);
    }
    session.stop();
    Ok(())
}
```

## Follow the network's clock

Needs UDP ports 319 and 320, so the `setcap` line of [Getting started](Getting-started#2-linux-only-permission-and-firewall) on Linux.

```rust
use std::{net::Ipv4Addr, thread::sleep, time::Duration};
use anyway_stream::ptp_service::{PtpConfig, PtpService};

fn main() -> std::io::Result<()> {
    let interface = Ipv4Addr::new(192, 0, 2, 10); // your wired interface
    // Follow domain 0. This clock never serves time.
    let ptp = PtpService::start_with(interface, PtpConfig::follow(0))?;
    for _ in 0..30 {
        let status = ptp.status();
        println!("{:?}, has a time to give: {}", status.role, ptp.clock().is_some());
        sleep(Duration::from_secs(1));
    }
    Ok(())
}
```

## Read a stream's description

With `anyway-stream-proto`. No sockets.

```rust
use anyway_stream_proto::sdp::Sdp;

const TEXT: &str = "v=0\r\no=- 1 1 IN IP4 192.0.2.10\r\ns=Stage left\r\nt=0 0\r\n\
m=audio 5004 RTP/AVP 97\r\nc=IN IP4 239.69.0.1/32\r\na=rtpmap:97 L24/48000/2\r\na=ptime:1\r\n\
a=ts-refclk:ptp=IEEE1588-2008:00-00-5E-FF-FE-00-53-01:0\r\na=mediaclk:direct=0\r\n";

fn main() {
    let sdp = Sdp::parse(TEXT).expect("a description");
    println!("{sdp:#?}");
}
```

## Steer a clock

With `anyway-ptp-servo`. This one simulates a clock that runs 5 ppm fast.

```rust
use anyway_ptp_servo::{KalmanConfig, KalmanServo, Sample, Servo, ServoState, StampSource};

fn main() {
    let mut servo = KalmanServo::new(KalmanConfig::default(), StampSource::Hardware, 0.0);
    // A local clock that runs 5 ppm fast, measured once a second.
    let (mut offset, mut freq) = (40_000.0, 0.0);
    for second in 0..60i64 {
        let sample = Sample {
            local_ns: second * 1_000_000_000,
            offset_ns: offset,
            delay_ns: Some(500.0),
            source: StampSource::Hardware,
        };
        let decision = servo.sample(&sample);
        if decision.state == ServoState::Jump {
            offset += decision.step_ns;
        }
        freq = decision.freq_ppb;
        offset += 5_000.0 + freq; // ppb over one second is ns
    }
    println!("offset {offset:.1} ns, steering {freq:.0} ppb");
}
```

It ends with the offset at zero and the steering at -5000 ppb.

## Good to know

- The protocol code is state machines with no I/O. Sockets and threads are in `net`, `ptp_service`, `receive_session` and `send_session`.
- Most settings structs are `#[non_exhaustive]`: make one with `new` or `default`, then set fields.
- `PtpConfig::follow` never leads. `PtpConfig::serve_by_quality` leads when it is the best clock.
- A program under the AGPL that you ship must offer its source. See [docs/licensing.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/licensing.md).

Controlling devices from Rust: [Anyway Control's crates](https://github.com/Anyway-Audio/anyway-control/wiki/Pick-a-crate).
