```python
"""CircuitPython Essentials Servo standard servo example"""
import time
import board
import pwmio
from adafruit_motor import servo

# create a PWMOut object on Pin A2.
pwm = pwmio.PWMOut(board.D2, duty_cycle=2 ** 15, frequency=50)

# Create a servo object, flatbush.
flatbush = servo.Servo(pwm)  

while True:
    for angle in range(0, 90, 10):  # 0 - 180 degrees, 5 degrees at a time.
        flatbush.angle = angle
        print(angle)
        time.sleep(0.05)
    for angle in range(90, 0, -10): # 180 - 0 degrees, 5 degrees at a time.
        flatbush.angle = angle
        print(angle)
        time.sleep(0.05)
```