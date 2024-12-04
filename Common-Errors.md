# No Permission to access serial port when on Linux

1. Run this command in the terminal to add the serial port to the current user
```bash
sudo usermod -a -G dialout $USER
```
2. Logout and log back in to apply the changes

# Plasma2040 not connecting

1. Download the [flash_nuke.uf2](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html#resetting-flash-memory) file
2. Plug the Plasma2040 in and press and hold the boot button then press the reset button
3. Copy the flash_nuke.uf2 file to the RPI-RP2 media device
4. Flash the Plasma2040 with the most recent [pico-vx.xx.x-pimoroni-micropython.uf2](https://github.com/pimoroni/pimoroni-pico) file that has been released, using the same method as before