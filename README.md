# ESP32 + L298N WASD Teleop (ROS2 Lyrical / Jazzy / Humble)

Control 2 motors on an L298N driver from your keyboard through ROS2:

```
Keyboard --> teleop_keyboard node --publishes--> /motor_cmd (std_msgs/String)
                                                        |
                                                        v
                                          serial_bridge node --USB serial--> ESP32 --> L298N --> motors
```

- `w` forward, `s` backward, `a` rotate left, `d` rotate right, `space` stop, `q` quit.

## 1. Wiring

| L298N pin | ESP32 pin | Notes |
|---|---|---|
| ENA | GPIO 14 | PWM speed, left motor |
| IN1 | GPIO 27 | left motor direction |
| IN2 | GPIO 26 | left motor direction |
| ENB | GPIO 25 | PWM speed, right motor |
| IN3 | GPIO 33 | right motor direction |
| IN4 | GPIO 32 | right motor direction |
| GND | ESP32 GND | must be shared |
| 12V/VCC | External battery pack | **not** the ESP32 5V pin |

Power the motors from an external supply into the L298N's screw terminals. Only tie GND together between the ESP32 and the L298N/motor supply — do not power the motors from the ESP32's 5V pin.

Adjust the pin numbers at the top of `esp32_firmware/esp32_firmware.ino` if your wiring differs.

## 2. Flash the ESP32

1. Open `esp32_firmware/esp32_firmware.ino` in the Arduino IDE (with ESP32 board support installed).
2. Select your ESP32 board and port.
3. Upload.
4. Open the Serial Monitor at 115200 baud — you should see `ESP32 L298N teleop ready.`

## 3. Build the ROS2 package

```bash
# from your ROS2 workspace, e.g. ~/ros2_ws
cp -r ros2_l298n_teleop ~/ros2_ws/src/
cd ~/ros2_ws
sudo apt install python3-serial   # if not already installed
colcon build --packages-select ros2_l298n_teleop
source install/setup.bash
```

## 4. Find your ESP32's serial port

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

Note which one appears (commonly `/dev/ttyUSB0`). You may need to add your user to the `dialout` group to access it without sudo:

```bash
sudo usermod -a -G dialout $USER
# log out and back in for this to take effect
```

## 5. Run

In one terminal:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run ros2_l298n_teleop serial_bridge --ros-args -p port:=/dev/ttyUSB0 -p baud:=115200
```

In a second terminal:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run ros2_l298n_teleop teleop_keyboard
```

Press `w a s d` to drive, `space` to stop, `q` to quit the teleop node.

## Notes / things worth knowing

- **Key-release isn't detectable from a terminal.** Holding `w` keeps sending `w` (harmless, terminal auto-repeat), but letting go of `w` does *not* automatically stop the motors — you need to press `space`. If you want true "stop on release" behavior, that requires a GUI window capturing real keydown/keyup events (e.g. a small `pygame` or Tkinter teleop window) instead of terminal input — happy to build that version if you'd like it instead.
- **Speed** is fixed at `DEFAULT_SPEED = 200` (0–255) in the firmware. Change that constant, or extend the protocol to send a speed value too, if you want adjustable speed from ROS2.
- **Rotation direction convention**: `a` spins left motor backward / right motor forward (turn left in place), `d` is the mirror. Swap `rotateLeft()`/`rotateRight()` in the firmware if your motors are wired to opposite sides.
- Tested logic is for **any current ROS2 distro** (Humble/Jazzy/Lyrical) — nothing distro-specific is used, just core `rclpy` and `std_msgs`.
