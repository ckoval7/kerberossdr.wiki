# Using Raspberry Pi GPIO to control RF Switches

This guide is intended to walk you through connecting solid state single pole, double throw (SPDT) RF switches to
ease the KerberosSDR calibration process. The switches are available for purchase on Tindie:
[Set of 4 SPDT RF Switches](https://www.tindie.com/products/lakeshorelabs/set-of-4-spdt-rf-switches-with-50-ohm-load/)

The software available on the
[ant_switch_ctrl branch](https://github.com/ckoval7/kerberossdr/tree/ant_switch_ctrl)
of my KerberosSDR fork provides an Auto Calibration feature to take advantage of the RF Switch hardware,
and by default is tied to RPi header pins 16 and 18. At this time, only RF1 (Header pin 16) is used.
I don't recommend leaving the control line for RF2 floating.

## Connecting the RF Switches

### Connect the RFC port of each switch to each port of the KSDR

[[/images/connected_no_jumpers.jpg]]

### Use the short jumpers to daisy-chain each switch

[[/images/connected_jumpers_topdown.jpg]]

[[/images/connected_jumpers_angled.jpg]]

### Connect the long jumper to the Raspberry Pi.

[[/images/long_jumper_ends.jpg]]

Connect the loose ends to the Pi.

#### Connect the the 3V3 (3.3 Volt) wire to GPIO pin 17

[[/images/pi_connection_odd_pins.jpg]]

#### Connect control wires 1 ans 2 to GPIO pins 16 and 18

#### Connect Ground to GPIO Pin 20

[[/images/pi_connection_even_pins.jpg]]

### Connect the long jumper to the switches

[[/images/long_jumper_connected.jpg]]
