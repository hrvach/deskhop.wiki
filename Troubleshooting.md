# Welcome to the DeskHop Troubleshooting Wiki!

## Troubleshooting

#### 1. Pressing caps-lock toggles leds correctly but mouse only works on output B

- Check ADuM1201 pin 3 connected to pico B pin 21 (GPIO 16)
- Check ADuM1201 pin 6 connected to pico A pin 17 (GPIO 13)

#### 2. Moving the mouse toggles leds correctly but keyboard only works on output A

- Check ADuM1201 pin 2 connected to pico B pin 22 (GPIO 17)
- Check ADuM1201 pin 7 connected to pico A pin 16 (GPIO 12)

#### 3. Keyboard only works on A, mouse only works on B

- Check both 1 and 2

#### 4. If I build from source, it doesn't work

Go to pico-sdk/lib/tinyusb and check what is the last commit you're on (git log), then do a 'git pull' and try rebuilding.

#### 5. I have multiple displays on a windows machine and cursor stays on one screen

It seems Microsoft KB5003637 update to Win 10 [brok^H^H^H^H changed the HID system behavior](https://answers.microsoft.com/en-us/windows/forum/all/kb5003637-ms-usb-hid-driver-absolute-positioning/90be17fd-45f3-4de4-8e5b-cc1c465324b5). I have no idea if it's going to be reverted at some point, the fix might be to either build a hid driver to report raw hid with MOUSE_VIRTUAL_DESKTOP flag or create a workaround to either have another "relative mode" mouse endpoint that sends a 1px delta when you reach the end of the screen or emulate that with a keyboard + accessibility mode numpad.

None of the solutions are particularly nice. :-|

#### 6. My mouse just moves horizontally or it does crazy dance around the screen

Try this [test_fw.zip](https://github.com/hrvach/deskhop/files/13894137/test_fw.zip), as it seems your device's descriptor might haven't been parsed/interpreted correctly. It would be helpful if you could [share the descriptor using usbhid-dump](https://github.com/DIGImend/usbhid-dump) if on Linux, or find an alternative on your OS.

#### 7. My mouse is slow

Seems to be related to more modern / Logitech mice, waiting for a device being shipped so I can try it and fix accordingly. In the meantime, test FW in #6 might help.
