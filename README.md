# MacOS9-Airport-Extreme

A **Mac OS 9 driver for Broadcom BCM4306 and BCM4318 802.11g cards** to connect with
**WPA2-Personal and open networks**, on Macs running Mac OS 9.2.2. It drives Apple's AirPort
Extreme cards, the A1026 and (since 3.0) the combo card built into later Macs, as well as Linksys
WMP54GS (PCI) and WPC54G (CardBus) adapters.

Apple never shipped an OS 9 driver for the AirPort Extreme card, and the original 802.11b AirPort card tops out
at WEP, which no modern network accepts. This driver puts a real, modern Wi-Fi connection on an OS 9-booting Mac
with its own hardware: it scans, joins WPA2-secured or open networks, remembers them, and rejoins on its
own at start-up, all from a native control panel and Control Strip module, with no Mac OS X involved.

> **Status: working on real hardware.** WPA2-Personal and open-network joins are tested on a Power Mac G4
> MDD with an A1026 (BCM4306) card and on a BCM4318 PCI card (Linksys WMP54GS) at full 802.11g speed. Since
> 2.0 it also supports the earliest A1026 cards, which use an older revision of the BCM4306 (confirmed on a
> PowerBook5,1), and since 3.0 the BCM4318 combo card built into later Macs (confirmed on an iBook G4 Mid 2005,
> PowerBook6,7), so every type of AirPort Extreme card is now covered. It is a hobby project, offered as-is; see
> [Limitations](#limitations).

## What you get

Three native OS 9 pieces:

- **AirPort Extreme** (system extension): the driver. BCM4306 and BCM4318 bring-up, an 802.11 station
  stack, a WPA2-Personal supplicant (PBKDF2 / 4-way handshake / CCMP), and the Open Transport DLPI glue so
  TCP/IP runs over it like any Ethernet port.
- **AirPort Extreme** (control panel): signal and status, on/off, scan and choose a network, enter a
  password once, forget a network, and an About box.
- **AirPort Extreme Strip** (Control Strip module, optional): signal, on/off, and choosing a network from the strip.

## Requirements

- A Mac that boots **Mac OS 9.2.2**. The **Power Mac G4 MDD FW800** (`PowerMac3,6`) is the primary tested machine;
  see [Compatibility](#compatibility) for other machines.
- A **Broadcom BCM4306 or BCM4318 802.11g card**. The common BCM4306 is Apple's **A1026** (PCI ID
  `14e4:4320`); the **BCM4318** (`14e4:4318`) is the later single-chip part, used on the A1126 / A1127
  Wi-Fi/Bluetooth combo cards and on PCI/CardBus adapters such as the Linksys WMP54GS. **Both are driven**,
  including the very earliest A1026 cards (see [Compatibility](#compatibility)). The driver checks the
  card at start-up and steps aside cleanly if it cannot drive it, so an unsupported card does no harm.
- **Broadcom firmware** is already embedded in the pre-built driver on the [Releases](../../releases) page,
  so if you use the download there is nothing extra to fetch. Only when you build from source do you retrieve
  it yourself, a one-line fetch described in [firmware/README.md](firmware/README.md).

## Install

The three pieces are available ready to install on the [Releases](../../releases) page: download and decode
them (they are BinHex `.hqx` files; StuffIt Expander on OS 9 handles them). Or build them yourself (see
[Building](#building)). Either way:

1. Put the driver (**AirPort Extreme Driver**) in the **Extensions** folder. If you installed an earlier
   build that was named `AirPortExtreme.shlb`, remove it first; two copies of the same driver fragment
   must not be present at once.
2. Put the **AirPort Extreme** control panel in **Control Panels**.
3. Put **AirPort Extreme Strip** in **Control Strip Modules**.
4. Restart. In the **TCP/IP** control panel choose *Connect via: AirPort Extreme* and close it to save.

## Compatibility

The first table below lists the OS 9-capable
G4s that took the discrete **A1026** card, and two with the combo card built in (see after the table):
all are expected to work, but only the rows marked Yes are confirmed.

**The earliest A1026 cards are supported too.** Some of the first A1026 cards use an older revision of
the BCM4306 chip (802.11 core revision 4) that needs older Broadcom firmware. Releases before 2.0
could not start it; 2.0 carries both firmware generations and picks the right one for the card. It is
confirmed on a 17-inch 1.0GHz PowerBook G4 (PowerBook5,1), joining a WPA2 network and browsing the web.


AIRPORT EXTREME (A1026) COMPATIBLE G4 MACS

| Model | Model ID | Confirmed working |
|---|---|---|
| Power Mac G4 MDD FW800 | PowerMac3,6 | Yes |
| eMac G4 1.25GHz (USB 2.0) | PowerMac6,4 | Unconfirmed |
| eMac G4 1.42GHz (2005) | PowerMac6,4 | Unconfirmed |
| iMac G4 15" 1.0GHz | PowerMac6,3 | Unconfirmed |
| iMac G4 17/20" 1.25GHz | PowerMac6,3 | Unconfirmed |
| Mac mini G4 (Early 2005) | PowerMac10,1 | Yes |
| Mac mini G4 (Late 2005) | PowerMac10,2 | Unconfirmed |
| iBook G4 (2003, Radeon 9200) | PowerBook6,3 | Unconfirmed |
| iBook G4 (2004, Radeon 9200) | PowerBook6,5 | Yes |
| iBook G4 (2005, Radeon 9550) | PowerBook6,7 | Yes |
| Al PowerBook G4 12" 867MHz | PowerBook6,1 | Yes |
| Al PowerBook G4 12" 1.0-1.5GHz | PowerBook6,2 | Unconfirmed |
| Al PowerBook G4 12" 1.0-1.5GHz | PowerBook6,4 | Yes |
| Al PowerBook G4 12" 1.0-1.5GHz | PowerBook6,8 | Unconfirmed |
| Al PowerBook G4 17" 1.0GHz | PowerBook5,1 | Yes |
| Al PowerBook G4 15" 1.0/1.25GHz | PowerBook5,2 | Unconfirmed |
| Al PowerBook G4 17" 1.33GHz | PowerBook5,3 | Unconfirmed |
| Al PowerBook G4 15" 1.33/1.5GHz | PowerBook5,4 | Yes |
| Al PowerBook G4 17" 1.5GHz | PowerBook5,5 | Yes¹ |
| Al PowerBook G4 15" 1.5/1.67GHz | PowerBook5,6 | Unconfirmed |
| Al PowerBook G4 17" 1.67GHz | PowerBook5,7 | Yes |

¹ On the reported PowerBook5,5, keep Apple's **AirPort AP Support** extension installed; see
[Coexistence](#coexistence-with-apples-airport-software).

AIRPORT EXTREME COMBO CARD (BCM4318) MACS

The iBook G4 (2005, PowerBook6,7) and the Mac mini G4 (Late 2005, PowerMac10,2) in the table above, and
the Al PowerBook G4 15"/17" DLSD (PowerBook5,8 / 5,9), have an A1126/A1127 Wi-Fi/Bluetooth combo card
built in instead of the A1026. It uses the BCM4318 chip, and since 3.0 it is driven too: confirmed on the
iBook G4 (2005). Let me know if you are able to test one of the others. Mac OS 9 does not start on the
iBook G4 (2005) as shipped: it needs the community's unsupported-G4 install and a modified Mac OS ROM.


OTHER CONFIRMED COMPATIBLE MACS*

| Model | Model ID | Via |
|---|---|---|
| Power Mac G4 MDD FW400 | PowerMac3,6 | PCI card |
| PowerBook G4 Titanium 667 DVI | PowerBook3,4 | CardBus |
| PowerBook G3 Wallstreet | --- | CardBus |

*This is not an exhaustive list. If you have a Mac running OS 9 that is not on the compatibility list, try 
running this driver with a compatible card and let me know if it works!


COMPATIBLE 802.11g BCM4306/BCM4318 NETWORKING CARDS

| Brand | Model | Form Factor | Confirmed |
|---|---|---|---|
| Apple | A1026 | Internal | Yes |
| Apple | Wi-Fi/Bluetooth combo card (BCM4318) | Internal | Yes |
| Linksys | WMP54G v1.x | PCI card | Unconfirmed |
| Linksys | WMP54GS v1.x | PCI card | Yes |
| Linksys | WPC54G v1.x | CardBus card | Yes |
| Linksys | WPC54GS v1.1 | CardBus card | Unconfirmed |

The unconfirmed cards SHOULD theoretically work but have yet to be tested.

Reports of success or failure are very welcome: please say which Mac, which card and its PCI ID, and what
happened.

## Coexistence with Apple's AirPort software

This driver is independent and runs alongside Apple's original AirPort software, so you do not need to
remove Apple's AirPort extensions. It claims the BCM4306 or BCM4318 card as its own Open Transport port
(`OTModl$AirPortBCM`), separate from Apple's driver for the original 802.11b card.

One caveat, and it is an Apple bug rather than this driver's: Apple's **AirPort AP** extension crashes at
startup if the **TCP/IP Preferences** file is missing or corrupt *and* no original 802.11b AirPort card is
present. If you do not use an original AirPort card, you can remove **AirPort AP**. You can usually remove
**AirPort AP Support** too (fine on a Power Mac G4 MDD), but on some Macs that has frozen the AirPort
Extreme control panel when it opens (reported on a PowerBook5,5); if that happens, put **AirPort AP
Support** back. **AirPort Driver** can stay (it just finds no card and idles). And do not delete TCP/IP
Preferences while **AirPort AP** is installed.

## Use

Open the **AirPort Extreme** control panel (or the Control Strip), pick a network from the list, and for a
WPA2 network type the password once. The Mac stores it in **AirPort Extreme Known Networks** (in the
Preferences folder) and rejoins on its own at every start-up. Open networks join with no password.

Energy Saver's sleep timer works while you are connected (since 2.0.1): the driver does nothing while the
connection is idle, so the Mac goes to sleep on schedule. Before 2.0.1 it kept the Mac awake.

If the card does not start up cleanly, which has been seen occasionally after a wake from sleep, the driver
restarts the card and tries once more by itself (since 2.0.2). Before 2.0.2, AirPort stayed off until TCP/IP was
switched to another port and back.

If your base station moves to another channel by itself, the driver finds it on its new channel (since 3.0).
Before 3.0 it could keep trying the old channel, where a strong base station can still be heard, and not
connect.

## Security

**WPA2-Personal** (PSK, CCMP) and **open** networks. A WPA3-transition network joins through its WPA2 half.
Not supported: WEP, the original WPA/TKIP, WPA3-only (SAE), or 802.1X / Enterprise.

Since 2.0.1 the driver refuses a frame too large for its receive buffer before decrypting it, drops replayed
or duplicate encrypted frames, drops unencrypted data on a secured network, and abandons a join whose
handshake fails its integrity check. Use 2.0.1 or later.

## Limitations

- Confirmed only on the Macs and cards listed as confirmed in [Compatibility](#compatibility); everything else
  relies on community reports.
- On the one early A1026 card tested so far, a join sometimes needed an automatic retry or two before it
  connected.
- No hidden-network ("closed SSID" / manual "Other...") entry yet.
- With a base station that presents several BSSIDs for one SSID, a join may occasionally come back from a
  different BSSID of the same network; this is being hardened.
- It is a hobby driver: expect rough edges, and do not rely on it where failure matters.

## Building

Each of `probe/` (the driver), `cpanel/` (the control panel) and `csm/` (the Control Strip module) is a
CMake project built with the [Retro68](https://github.com/autc04/Retro68) PowerPC toolchain. The exact
`cmake` configure line is in the comment at the top of each `CMakeLists.txt`; the driver's final target is
`AirPortDriver`. Host-side unit tests (the pure logic: scan parsing, the known-networks store, the panel
view) build with a normal `cc` and run on the development machine.

## Credits and license

Built by reverse-engineering and adapting Linux **b43** / **mac80211**, BSD **bwi(4)**, and the **hostap**
project (the WPA2 crypto); see [CREDITS](CREDITS). Released under the **GNU General Public License v2**; see
[LICENSE](LICENSE).

The four fixes that made the built-in combo card work in 3.0 are by Bruno Castelló
([brunocastello](https://github.com/brunocastello)), from his fork of this project. Thank you, Bruno.

AirPort and AirPort Extreme are trademarks of Apple Inc. This is an independent, unofficial driver, not
affiliated with or endorsed by Apple.

## Related

- [MacOS9-USB2-EHCI](https://github.com/UnexpectedBomb/MacOS9-USB2-EHCI): USB 2.0 for Mac OS 9
- [MacOS9-FW800-FireWire](https://github.com/UnexpectedBomb/MacOS9-FW800-FireWire): FireWire 800 fix
- [MacOS9-Bluetooth](https://github.com/UnexpectedBomb/MacOS9-Bluetooth): Bluetooth keyboards and mice for Mac OS 9
