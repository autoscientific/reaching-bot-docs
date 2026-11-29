# Getting started with Device Manager

!!! info "This is the legacy application"
    ReachingBot Device Manager (RBDM) is the original PySide6 desktop app. It is
    still supported and is currently the **only** application that performs ML
    video scoring. For new work, see the [ReachingBot app](../app/index.md), and
    [Moving from Device Manager](../app/migrating.md) for how the two compare.

Before installing, assemble the hardware and, if you connect over USB, install the drivers:

1. [Hardware setup and assembly](../hardware/setup.md)
2. [Device drivers](../hardware/drivers.md) (USB connections only; skip if you use a PoE switch)

## Installation of ReachingBot Device Manager

A link to the latest ReachingBot device manager software can be downloaded and installed from the [Downloads Page](downloads.md).

Follow the on-screen instructions until the desktop application is installed. Windows and Mac OSX installers are available. Please note that the Mac OSX installer is not backwards compatible and requires firmware version 3>.

A walkthrough of ReachingBot Device Manager can be found [here](https://youtu.be/fuWDxj7Tz7A).

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/fuWDxj7Tz7A" title="ReachingBot Device Manager walkthrough" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

## Next

- [Pellet detection](../reference/pellet-detection.md) — tune the detector for your pellets
- [Video recording modes](../reference/video-recording-modes.md) — segmented vs continuous capture
- [Outcome classification](outcome-classification.md) — the ML video classifier
- [Troubleshooting](troubleshooting.md)
