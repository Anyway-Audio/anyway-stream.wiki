# Use the crates

For Rust programmers. Every example here was compiled against `anyway-stream` 0.1.0-beta.13 with the Anyway Base crates at 0.1.0-beta.12.

| Crate | Use it to | No standard library? |
|---|---|---|
| [`anyway-stream`](https://docs.rs/anyway-stream/0.1.0-beta.13) | Find, receive and send streams; run a PTP clock | No |
| [`anyway-stream-audio`](https://docs.rs/anyway-stream-audio/0.1.0-beta.13) | Play and capture on sound devices | No |
| [`anyway-stream-proto`](https://docs.rs/anyway-stream-proto/0.1.0-beta.12) | Read and write RTP, SDP, SAP and PTP messages | Yes, with `alloc` |
| [`anyway-ptp-servo`](https://docs.rs/anyway-ptp-servo/0.1.0-beta.12) | Steer a clock from measured offsets | Yes |
| [`anyway-dns`](https://docs.rs/anyway-dns/0.1.0-beta.12) | Multicast DNS and DNS-SD | Yes, with `alloc` |
| [`anyway-card-bridge`](https://docs.rs/anyway-card-bridge/0.1.0-beta.13) | Join a sound card to streams | No |

Rust 1.95 or later. On Linux, `anyway-stream-audio` needs the ALSA development files.

## Add them

Name the exact version. Cargo does not pick a pre-release by itself, and any beta may change the API.

```
cargo add anyway-stream@=0.1.0-beta.13
```

`anyway-stream-proto`, `anyway-ptp-servo` and `anyway-dns` live in [Anyway Base](https://github.com/Anyway-Audio/anyway-base), which every Anyway product shares. Do not pin these with `=`: name a version, and let cargo take a later one.

```
cargo add anyway-stream-proto@0.1.0-beta.12
```

**Coming from 0.1.0-beta.7?** A `match` on `phc_tools::ServoKind` needs a `_` arm, `phc_tools::make_servo` takes an oscillator, and `phc_tools::sys::Method` has a new variant. If your program sets `PtpConfig::allowed_grandmasters`, [make that list again](PTP-basics-and-domains#new-clock-identities-from-010-beta9), and show the user what `PtpService::allow_list_warning` says. The rest: [CHANGELOG](https://github.com/Anyway-Audio/anyway-stream/blob/main/CHANGELOG.md).

`anyway-stream-proto` and `anyway-dns` are frozen: no breaking change is planned before 1.0. The rest may still change. See [docs/stability.md](https://github.com/Anyway-Audio/anyway-stream/blob/main/docs/stability.md).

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
