# iHome iP97 Docking Station

I bought this device because it was $2
and I was curious what's inside of it.

Goodwill frequently has similar devices,
and I assumed they weren't very hackable.
But I figured I might as well actually check.

![case_top.jpg](photos/case_top.jpg)

![case_front.jpg](photos/case_front.jpg)

![case_rear.jpg](photos/case_rear.jpg)

![case_bottom.jpg](photos/case_bottom.jpg)

## Checklist

- [X] Reference materials
    - [X] Manufacturer docs
    - [N/A] Firmware updates
    - [N/A] OpenWRT support
    - [N/A] Pinouts
- [N/A] Factory reset
- [X] External documentation
- [X] Case opened
- [X] Internal documentation
- [ ] Dumped ROM .reset
- [ ] Extracted FW parts, inspected
- [ ] Factory reset with boot
- [ ] Dumped ROM regular
- [ ] Booted
- [ ] Root shell
- [ ] Pull stats
    - [ ] `uname -a`
    - [ ] `busybox --help`
    - [ ] `cat /proc/mtd`

## Critical Info

![case_bottom_label.jpg](photos/case_bottom_label.jpg)

```text
(Serial) 05H9F0
iHome   Model: iP97
Frequency Range : AM 540 - 1700 kHz
                  FM 88 - 107.9 MHz
Clock Backup: CD 3V "AA" Size x 2
AC Adaptor: DC 7.5V 2.14A -C+
Service No: iP97-A-A
```

## Reference material:

* [Manufacturer reference](https://cdn.ihomeaudio.com/media/product/files/iP97_IB.pdf)

## Inside

Many phillips-head screws.

### Boards

One mainboard, one larger board for switches, 
and then two smaller board off it for jog wheels.

There's also a display, which I didn't remove from the mainboard.

There is a small board for the connection with the iPod/iPhone device,
and another at the battery compartment

#### Mainboard

![board_mainboard_1.jpg](photos/board_mainboard_1.jpg)

##### Device Connector

![conn_usb.jpg](photos/conn_usb.jpg)

#### Center Switch Board

![board_switches.jpg](photos/board_switches.jpg)

![board_switches_2.jpg](photos/board_switches_2.jpg)

#### Side Boards

![board_dial_1.jpg](photos/board_dial_1.jpg)

![board_dial_2.jpg](photos/board_dial_2.jpg)

#### Device Connection

![board_usb.jpg](photos/board_usb.jpg)

#### Battery

![board_battery.jpg](photos/board_battery.jpg)

### Chips

#### CD3314E0 I2C Digital Audio Processor

![chip_CD3314E0.jpg](photos/chip_CD3314E0.jpg)

#### Motorola MC4558 Dual Op Amp

![chip_JTC_WGA1.jpg](photos/chip_JTC_WGA1.jpg)

#### M

![chip_M.jpg](photos/chip_M.jpg)

#### Valence AP909-LQ-L

![chip_Valence_AP909.jpg](photos/chip_Valence_AP909.jpg)

```text
Package: TQFP-100
```

### Speakers

The speakers in this thing look pretty nice, for small self-contained units.

![speaker_left.jpg](photos/speaker_left.jpg)

### Firmware

Didn't try to extract it

### Conclusion: Meh

Google tells me that the memory on this device is probably one-time-programmable.
While there is a UART, it's meant to communicate with only the iPod/iPhone,
so I don't think it will be very interesting.
Also, I don't have an iPod/iPhone.
