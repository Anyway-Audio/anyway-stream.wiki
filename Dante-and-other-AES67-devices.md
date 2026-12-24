# Dante and other AES67 devices

How to make other makers' gear and Anyway talk. This page is for Anyway Stream and Anyway Route alike.

**What we have tried:** one kind of device, the Dante AVIO USB-C adapter. Everything else on this page follows from the standards and is marked so. See [Compatibility](Compatibility).

## Dante devices

Anyway speaks AES67, not Dante's own protocol. The Dante device must support AES67 mode.

**To hear a Dante device:**

1. In Dante Controller, open the device. On the **AES67 Config** tab, set AES67 Mode to **Enabled**.
2. **Restart the device.** Without a restart it stays silent.
3. In the Routing view choose **Device**, **Create Multicast Flow**. Pick the device, tick **AES67 Flow** and the channels, and click **Create**. An ordinary Dante flow is not AES67.
4. `anyway discover`, or Anyway Route's page, now lists the stream. Allow a minute.

**To send to a Dante device:**

1. Send at 48 kHz, L24, 1 ms packets, in a group inside 239.69.0.0/16. Those are Anyway's defaults.
2. In Dante Controller the stream appears as an AES67 transmitter. Subscribe the receiving channel to it there.

We have played a stream from `anyway send` on an AVIO this way. AVIOs have played sends from Anyway **Route** too, for three hours: [what was tested](https://github.com/Anyway-Audio/anyway-route/wiki/Compatibility).

**Things to know:**

- Anyway cannot change a Dante device's settings or routing. Dante Controller still does that.
- Dante's AES67 mode is multicast only.
- **The clock:** an AVIO announces priority1 249, so it leads a computer running Anyway. That is as it should be. Other Dante devices may announce other values.
- **On a Mac with Wi-Fi and a cable**, Dante Controller may listen for announcements on Wi-Fi only. Put it on the wired interface.
- **A USB-C AVIO powered over PoE** does not show up as a USB sound card on a Mac. Turn PoE off on its port if you want that.

## RAVENNA devices

Anyway looks for RAVENNA sessions by multicast DNS and fetches their descriptions by RTSP. It has only been tried against stand-ins. If yours is not found, fetch its description directly:

```
anyway receive --rtsp rtsp://192.0.2.20/by-name/SESSION --interface 192.0.2.10 --no-serve --play
```

For a receiver that finds streams the RAVENNA way, send with `anyway send --serve-sdp`. Anyway Route lists its sends this way by itself.

## Any other AES67 or ST 2110-30 device

Set these to match on both sides:

| Setting | Start with |
|---|---|
| Sample rate and format | 48 kHz, L24 |
| Packet time | 1 ms |
| Channels | 1 to 8 |
| PTP domain | 0, or 127 in an ST 2110 plant |
| PTP version | If the device ignores Anyway's clock, use `--ptp-minor-version 0` |
| Announcements | SAP. If the device has none, exchange SDP files |

With no announcements, use files:

```
anyway receive --sdp stream.sdp --interface 192.0.2.10 --no-serve --play
anyway send --interface 192.0.2.10 --name "To desk" --no-serve --sdp-out to-desk.sdp
```

In an ST 2059-2 plant, add `--ptp-profile st2059-2`.

## What will not work

- Encrypted streams. They are listed with `!` and refused.
- Dante streams that are not AES67 flows.
- Devices that need a set-up conversation (SIP) before they send.

## Tell us

A report from any device, working or not, helps the project most: [Help wanted](Contributing-and-help-wanted). For control gear, see [Other makers' AES70 devices](https://github.com/Anyway-Audio/anyway-control/wiki/Other-makers-AES70-devices).
