# Using Raspberry Pi GPIO to control RF Switches

This guide is intended to walk you through connecting solid state single pole, double throw (SPDT) RF switches to
ease the KerberosSDR calibration process. The switches are available for purchase on Tindie:
[Set of 4 SPDT RF Switches](https://www.tindie.com/products/lakeshorelabs/set-of-4-spdt-rf-switches-with-50-ohm-load/)

The software available on the
[ant_switch_ctrl branch](https://github.com/ckoval7/kerberossdr/tree/ant_switch_ctrl)
of my KerberosSDR fork provides an Auto Calibration feature to take advantage of the RF Switch hardware,
and by default is tied to RPi header pins 16 and 18.

## Connecting the RF Switches

