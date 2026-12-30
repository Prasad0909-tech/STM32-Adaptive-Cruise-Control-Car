# STM32 Adaptive Cruise Control Model Car

A small model car that controls its own speed based on the distance to an obstacle or a vehicle ahead. It demonstrates the basic idea behind Adaptive Cruise Control (ACC) in modern cars, built on an STM32F446RE microcontroller.

![Car front view](image/car_front.jpg)
![Car side view](image/Car_sideview.jpg)

## How It Works
1. An HC-SR04 ultrasonic sensor at the front sends a pulse and returns an echo.
2. The STM32F446RE times the echo with the DWT cycle counter and calculates the distance.
3. The distance selects one of the speed levels below.
4. TIM3 and TIM4 generate 1 kHz PWM for two L298N drivers, which run four motors.
5. If the echo does not arrive within 30 ms, the motors stop.
6. The loop repeats after a 100 ms delay.

## Speed Levels
| Distance | PWM duty cycle |
|----------|----------------|
| 7 cm or less | 0% (stop) |
| Above 7 to 15 cm | 25% |
| Above 15 to 20 cm | 50% |
| Above 20 to 30 cm | 75% |
| Above 30 cm | 100% |

## Hardware Used
| Component | Purpose |
|-----------|---------|
| STM32F446RE (Nucleo) | Measures, decides and controls |
| HC-SR04 ultrasonic sensor | Measures distance |
| 2 x L298N motor drivers | Supplies motor current the STM32 pins can't provide |
| 4 x N12 gear motors | Drive the wheels |
| 3 x 3.7V Li-ion cells | Power supply |
| Jumper wires, chassis | Connections and body |

## Pin Connections
| Signal | STM32 Pin | Connected To |
|--------|-----------|--------------|
| Trigger | PA8 | HC-SR04 TRIG |
| Echo | PB4 | HC-SR04 ECHO |
| PWM | PB6, PB7 | Driver 1 ENA, ENB |
| Direction | PB0, PB1, PB2, PB3 | Driver 1 IN1 to IN4 |
| PWM | PC8, PC9 | Driver 2 ENA, ENB |
| Direction | PA0, PA1, PC0, PC1 | Driver 2 IN1 to IN4 |

## Software and Tools
- Language: Embedded C
- IDE: STM32CubeIDE (with STM32CubeMX configuration, HAL drivers)
- Peripherals used: GPIO, DWT cycle counter (distance measurement), TIM3 and TIM4 PWM (motor speed control)

## How to Build and Run
1. Clone this repository.
2. Open STM32CubeIDE and import the project (File > Import > Existing Projects into Workspace).
3. Build the project and flash it to the STM32F446RE using ST-Link.
4. Power the motor driver from the Li-ion pack and place the car on the floor.

## Future Improvements
- Add PID control for smoother speed regulation
- Use a more accurate sensor (such as LiDAR or ToF)
- Add a display for live distance and speed
- Add emergency braking with an additional sensor

## Author
**Prasad Vinchurkar**
E&TC Engineering, R C Patel Institute of Technology, Shirpur
Email: prasadvinchurkar0@gmail.com
