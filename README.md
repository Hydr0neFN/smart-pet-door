**English** · [繁體中文](README.zh-TW.md)

# Smart Pet Door

A pet door that behaves like a real door. Two insulated leaves stay shut until a radar sees something walk up, then two stepper motors swing them open. It runs on an ESP32-C6 and was a Group 2 project at Hanze University of Applied Sciences. The repo is archived.

<img width="720" alt="The door with both leaves swung open and a dog looking through the opening" src="docs/img/door-open.jpg" />

Why bother: a plain flap leaves a gap in the wall all day, and heat goes through it. This one has 20 mm PIR foam panels with a rubber gasket (R ≈ 0.87 m²·K/W, computed from the foam thickness), and the motors stay powered at standstill to resist a push.

## How the door decides

One **LD2410** 24 GHz radar looks inside, one looks outside. The access mode says which side may open the door. A **VL53L1X** time-of-flight (ToF) sensor looks down the doorway and reverses the door if something is in the way while it closes.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> CLOSED
    CLOSED --> OPENING : radar on an allowed side
    OPENING --> OPEN : leaves at 180°
    OPEN --> CLOSING : side clear for 3 s
    CLOSING --> CLOSED : both leaves shut
    CLOSING --> OPENING : ToF sees an obstacle
    OPENING --> CLOSING : mode set to LOCKED
```

With the motion settings in the code (800 steps/s, 400 steps/s², 1/16 microstepping) a 180° swing takes 4 s. That is arithmetic, not a stopwatch.

## Counting the pets

The same ToF beam splits "somebody walked past a radar" from "somebody went through". A pass counts only if one radar fires, then the beam breaks, then the radar on the other side sees it.

```mermaid
flowchart TD
    I["Idle"] -->|"only one side's radar"| A["Armed: direction known"]
    A -->|"beam breaks within 4 s"| C["In the doorway"]
    A -->|"nothing"| I
    C -->|"beam clear, far radar sees it"| N["Count +1 in / -1 out"]
    C -->|"3 s with no far radar, or 8 s in the beam"| I
    N -->|"1.5 s cooldown"| I
```

The count never goes below 0. Over Zigbee it shows up as "occupied" plus a number.

## Things that bit us in bring-up

- **One leaf never moved.** With FastAccelStepper the second motor took no steps, so the door sat in OPENING forever, although its driver answered fine over SPI. We suspected the hardware step-generation channels on the C6 and moved to AccelStepper, which pulses STEP/DIR from software on any GPIO.
- **A "healthy" driver with no motor power.** The TMC2130 reports its version over SPI even without the 12 V supply, because SPI runs from 3.3 V. The firmware now reads the charge-pump undervoltage flag and warns.
- **The motors stuttered once a second.** That was the debug log: a blocking telnet write stalled the loop that generates the step pulses. The log now drops a line rather than wait.

## Build and run

You need [PlatformIO](https://platformio.org/). The official `espressif32` platform has no Arduino support for the C6, so `platformio.ini` pins the [pioarduino](https://github.com/pioarduino/platform-espressif32) fork (Arduino-ESP32 v3.x).

> **The committed code does not move the door.** `src/main.cpp` is left in sensor bring-up mode: `SENSOR_DEBUG 1` streams readings and skips the door logic, and `USE_TOF 0` turns off anti-pinch and counting. Set `SENSOR_DEBUG 0` and `USE_TOF 1` for the behaviour described above.

```bash
pio run -e debug-wifi                   # Wi-Fi telnet log, no Zigbee (default)
pio run -e deploy-zigbee -t upload      # Zigbee end device
pio device monitor -b 115200            # USB log, only with USE_RADAR_IN 0
```

For the Wi-Fi builds, put your network into `WIFI_SSID` and `WIFI_PASS` in `src/main.cpp`, then connect to `petdoor.local:23`. A client that connects late first gets the last 2 KB of the log.

The inside radar sits on UART0, the same pins as the USB-serial console. Once it is wired, only the Wi-Fi builds have a live log, over telnet.

## Limits

- **Zigbee hubs.** Lock state, occupancy and pet count use standard clusters. The 4-way access mode is a Multistate Output, which ZHA [does not support yet](https://github.com/zigpy/zha/issues/479) and Zigbee2MQTT does not pick up automatically, so a hub needs extra work to select it. No hub test is recorded in the repo. [Details](docs/zigbee.md).
- **No OTA.** The Zigbee image does not fit twice into 4 MB of flash.
- **No stall detection.** StallGuard does not work together with the quiet StealthChop mode, so obstacles are the ToF sensor's job.

## More

- [Hardware](docs/hardware.md): parts, features, GPIO pin map.
- [Configuration](docs/configuration.md): compile-time options and bring-up switches.
- [Zigbee, access modes and safety](docs/zigbee.md): the 4 modes, the endpoints, implementation notes.
- [Roadmap and authors](docs/roadmap.md): done, open, and who built it.

## License

MIT. See [LICENSE](LICENSE).
