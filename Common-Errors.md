# No Permission to access serial port when on Linux

1. Run this command in the terminal to add the serial port to the current user
```bash
sudo usermod -a -G dialout $USER
```
2. Logout and log back in to apply the changes