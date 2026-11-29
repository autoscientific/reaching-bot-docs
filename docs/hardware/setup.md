# Hardware setup and assembly

This page applies to **both** applications — the ReachingBot app and the legacy
ReachingBot Device Manager drive the same hardware over the same connection.

Once the hardware is assembled and connected (plus the [device drivers](drivers.md)
if you connect over USB), pick the software you want to run:

- [ReachingBot app](../app/index.md) — the current desktop app
- [ReachingBot Device Manager](../rbdm/getting-started.md) — the legacy app, still required for video scoring

## Connection layout

There are two ways to connect your ReachingBots to your PC. Choose the one that
matches the hardware you have:

| Option | What carries power and data | Device drivers needed? |
| --- | --- | --- |
| [USB hub](#option-1-usb-hub) | A powered USB hub, with one USB cable per ReachingBot | **Yes** — install the [device drivers](drivers.md) once per PC |
| [PoE switch](#option-2-poe-switch) | A PoE (Power over Ethernet) switch, with one Ethernet cable per ReachingBot | **No** — skip the driver step |

Both options work with either application.

### Option 1: USB hub

With this option, ReachingBots are connected to your PC via the supplied powered USB hub. Connect each ReachingBot to one of the 7 USB ports on the powered hub that are blue. These ports can supply power to the devices and also allow your PC to communicate with them too. The bottom most three can only supply power so should not be used.

You can also connect your ReachingBot directly to your PC using the supplied USB A - USB C cable , but, be mindful that your PC may not be able to supply its required power, and lead to unstable behaviour. For this reason, it is recommended that the supplied powered USB hub is used.

![Group 9.png](../assets/Group_9.png)

Once connected over USB, install the [device drivers](drivers.md) so your PC can
recognise the ReachingBots.

### Option 2: PoE switch

If you're using a PoE (Power over Ethernet) switch instead of the USB hub, a single Ethernet cable carries both power and data from the switch to each ReachingBot. A PoE splitter next to each ReachingBot separates that into power and data for the Raspberry Pi:

!!! note "What's in the box"
    The PoE switch's power supply has a UK plug. The Ethernet cables from the switch to each ReachingBot are supplied, but the cable from the switch to your computer is not.

1. Plug the PoE switch into a power outlet using its power supply.
2. Run an Ethernet cable from one of the switch's PoE ports to the input of each ReachingBot's PoE splitter.
3. Plug the splitter's **USB-C lead** into the Raspberry Pi's USB-C power port.
4. Plug the splitter's **Ethernet lead** into the Raspberry Pi's Ethernet port.
5. Connect your computer to any free port on the switch.

The detail at the bottom of the diagram shows where the two splitter leads plug into the Raspberry Pi.

![Connecting ReachingBots to a PoE switch](../assets/poe-connection-layout.svg)

You don't need to install the device drivers when connecting with a PoE switch.

## Chamber assembly

Chambers are made from clear acrylic panels that assemble together using the supplied M3 x 20 mm screws and square nuts. Use [this video](https://www.youtube.com/watch?v=szwCmlw77bg) as a visual guide on how to assemble these chambers. In order to increase the contrast between the pellets and the background from with the camera frame, a dark backdrop is also supplied, which can be inserted into the front panel.

<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/szwCmlw77bg" title="Chamber assembly" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

### Positioning the reservoir

The chamber remains in a fixed position; it is the reservoir (dispensing unit) that moves. Four pins under the reservoir run in guide slots in the acrylic base, and a clamp on each side of the reservoir holds it in place.

![The reservoir on the acrylic base in front of the chamber, with one of its clamps circled](../assets/hardware/reservoir-overview.svg)

The reservoir can:

- **slide forwards or back** along the guides, towards or away from the chamber's front panel. In the shaping position it touches the front panel; in the furthest position it sits 5 mm back.
- **shift sideways** by 2.5 mm either way, to line up the spoon with the slot in the front panel. This is only possible in the furthest position.

It cannot be raised or lowered.

To move the reservoir:

1. Loosen both clamps.
2. Slide the reservoir towards or away from the front panel, or shift it to one side.
3. Line up the spoon with the slot in the front panel.
4. Tighten both clamps.

![Top views of the reservoir in the shaping position, touching the front panel, and in the furthest position, 5 mm back, with a to-scale drawing of a guide slot](../assets/hardware/reservoir-positions.svg)

![Close-up of a reservoir clamp and a guide pin](../assets/hardware/reservoir-clamp.svg)

Note, when the dispenser is positioned in the “shaping” position, i.e. as close to the front panel of the chamber as possible, the backdrop will need to be positioned within the chamber. This can be re-positioned to the outside of the chamber once the animal learns to grasp for pellets with the dispenser in its furthest position if the user wishes to do so.

## Next

- **Connected with the USB hub?** Install the [device drivers](drivers.md) — you only need to do this once per PC.
- **Connected with a PoE switch?** No drivers are needed. Go straight to the
  [ReachingBot app](../app/install.md) or [ReachingBot Device Manager](../rbdm/getting-started.md).
