# Debugging DeskHop
(kindly provided by [Jan Almeroth](https://github.com/jalmeroth/deskhop/wiki/Debugging))

## Build for debugging

To build DeskHop for debugging, put the follow new lines into your `CMakeLists.txt`:

```
set(CMAKE_BUILD_TYPE "Debug")
# set(LOG 2) # standard level is 1
```

make sure to put these before `include(pico_sdk_import.cmake)`.

To get a CBC serial device add this line:

```
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DDH_DEBUG=1")
```

after `set(CMAKE_C_FLAGS "-Ofast -Wall -mcpu=cortex-m0plus -mtune=cortex-m0plus -funroll-loops")`.

So the final result will look something like this:

```
[…]
set(CMAKE_BUILD_TYPE "Debug")
set(LOG 2)
include(pico_sdk_import.cmake)
set(CMAKE_C_FLAGS "-Ofast -Wall -mcpu=cortex-m0plus -mtune=cortex-m0plus -funroll-loops")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DDH_DEBUG=1")
[…]
```

## Serial Wire Debug (SWD)

DeskHop can be debugged and flashed via SWD, you can use a third Raspberry Pi Pico and the [picoprobe](https://github.com/raspberrypi/debugprobe) firmware therefore. For more information check out the [Getting started with Raspberry Pi Pico](ihttps://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf) guide.

![321784062-4b70be3e-9a17-4cc1-8711-835dd0e9efe4](https://github.com/hrvach/deskhop/assets/7192749/f5f35087-b5d2-44c2-af92-7dd18209fbf0)


## OpenOCD

Flashing device A:

```
# workdir: /path/to/deskhop
openocd -f pico-sdk/lib/tinyusb/hw/bsp/rp2040/rp2040-openocd.cfg -s /path/to/openocd/ -c "program build/board_A.elf verify reset exit
```

Reboot device:

```
# workdir: /path/to/deskhop
openocd -f pico-sdk/lib/tinyusb/hw/bsp/rp2040/rp2040-openocd.cfg -s /path/to/openocd/ -c "init; reset; exit"
```

Enable remote debugging:

```
# workdir: /path/to/deskhop
openocd -f pico-sdk/lib/tinyusb/hw/bsp/rp2040/rp2040-openocd.cfg -s /path/to/openocd/
```
