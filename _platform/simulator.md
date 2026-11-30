---
title: Simulator
summary: Run the opmodes on a laptop, on a simulated robot, from a Driver Station in the browser, with gamepads and the field view.
---

## Running it

The robot's code can run on a laptop, on a simulated robot: before the robot is built, between practices, or to try a
change before it goes to the robot.

```
./gradlew :TeamCode:simulate
```

In Android Studio, it is in the **Gradle** tool window, under **TeamCode › Tasks › robot › simulate**. It builds the
module, then opens a Driver Station in the browser at <http://localhost:8080/bear/driverstation>. It runs until you stop
it: Ctrl+C in a terminal, or the stop button in Android Studio.

The opmodes run their own code, unchanged. Every device the robot's code asks for is there, so the robot and its parts
work as on the Control Hub: config, choices in INIT, actions, the path follower, logs.

## The Driver Station page

Pick an opmode, then press INIT, START and STOP, as on the Driver Station. Next to the buttons are the Driver Station's
lines and the [field view]({{ '/platform/telemetry/' | relative_url }}#the-field-view), with the robot on the field.

- An autonomous stops after 30 seconds, and the TeleOp its `preselectTeleOp` names is picked next.
- The robot stays on the field from one opmode to the next, as a real one does: TeleOp starts where autonomous ended.
  Until it moves, it stands wherever the opmode's code says it is, like `robot.localizer.pose = start`, as if the
  drivers had put it down there.
- An app with several robots (see [Robots and parts]({{ '/platform/robots/' | relative_url }})) has a list of robot
  configurations too. With only one, that one is picked.

The [graphs page and the settings page]({{ '/platform/telemetry/' | relative_url }}#the-robots-web-pages) are there too,
as on the robot: commands start from their buttons, and settings changed on the settings page apply right away. Those
changes, and the choices the opmodes remember, are kept in the module's `build/simulator` folder, until the project's
`config.properties` changes.

## Gamepads

Gamepads plugged into the laptop are gamepads 1 and 2, in the order they show up: press a button on one with the page
open. A Logitech F310 needs the switch underneath on **D**: on **X**, a Mac doesn't see it at all. Switch it back to
**X** for the Driver Hub.

The keyboard is gamepad 1 too, while the page has the focus:

| Keys             | Gamepad                                |
|------------------|----------------------------------------|
| W A S D          | left stick                             |
| Q E              | right stick left and right: turning    |
| arrow keys       | dpad, like the INIT menu's             |
| I J K L          | Y, X, A, B, laid out as on a gamepad   |
| U O              | left and right bumper                  |
| Backspace, Enter | back, start                            |

When the page stops sending, like when its tab is closed, the gamepads let go within a second.

## One opmode at a time

```
./gradlew :TeamCode:simulate --opmode="Auto"
```

runs one opmode and ends: INIT, START a second later, and STOP after 30 seconds for an autonomous, or when you stop it
for a TeleOp. The Driver Station's lines go to the output every second, with the log. `--seconds=10` changes how long
it runs, `--robot=betaDecode` picks the robot configuration, and `--port=8090` where the pages are.

## What is simulated

| Part                              | In the simulator                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------|
| Mecanum drive                     | drives by the powers its wheels get, up to a top speed, from the power it takes to start moving, with a lag before it reaches a new speed. The walls stop it. |
| Pinpoint                          | reports where the robot is, exactly                                              |
| Motors                            | turn at the speed their power gives, or that the hub holds them at, and their encoders count. A flywheel spins up and coasts down. |
| Servos                            | turn to their position at a servo's speed; a servo axis's encoder follows its servo |
| Battery                           | steady at `sim.battery`                                                          |
| Sensors                           | see nothing: distance sensors nothing in range, switches not pressed            |

Not yet: game elements, cameras, other robots, and the Pinpoint's lag and noise.

## Making it move like your robot

These settings, in the robot's config, tell the simulator how the robot moves. Only the simulator reads them; on the
robot, they are no problem. The defaults are Beta's, a 12 kg mecanum robot on 435 rpm motors.

| Setting                                              | Default                  | What                                       |
|------------------------------------------------------|--------------------------|--------------------------------------------|
| `sim.topSpeed`, `topStrafeSpeed`, `topTurnSpeed`     | 150cm/s, 125cm/s, 330deg/s | forward, sideways, and turning, at full power on 12 V |
| `sim.frictionPower`, `frictionStrafePower`, `frictionTurnPower` | 0.08, 0.15, 0.07 | the power it takes to start moving each way |
| `sim.lag`                                            | 150ms                    | how long the robot takes to get two thirds of the way to a new speed |
| `sim.battery`                                        | 12.5                     | the battery's voltage                      |
| `sim.motorSpeed`                                     | 2800                     | encoder ticks per second at full power: right for goBILDA and REV HD Hex motors, whatever their gearbox |
| `sim.motorLag`, `flywheelLag`                        | 100ms, 300ms             | how long motors, and a flywheel's, take to change speed |
| `sim.servoTravel`                                    | 600ms                    | how long a servo takes from position 0 to 1 |

The [Tune opmode]({{ '/platform/tuning/' | relative_url }})'s characterizations measure the first ones on your robot:
the top speed forward, sideways and turning, and the power that starts it moving each way. The walls stop the robot as
big as `robotSize.length` and `robotSize.width` say, 18 inches each by default; the field view draws it that big too.

To run the module's code on a laptop, the plugin sets the module's unit tests to let Android's own methods do nothing,
which the Android Gradle plugin calls `unitTests.returnDefaultValues`.
