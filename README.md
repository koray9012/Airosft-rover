<p align="center">ESP32 Airsoft Rover (Enemy Roomba)</p>
<p align="center">By Koray</p> 

![image](https://raw.githubusercontent.com/koray9012/Airosft-rover/refs/heads/main/20260823_182623.jpg)

An automated and Wi-Fi-controlled robotic airsoft platform built on an ESP32. It features an onboard erratic combat state machine, low-latency mobile web control, and a remote-triggered firing mechanism via an onboard MOSFET.

## Key Features

* **High Range Operation Mode**
  * *Manual Web Control:* Hosts its own Wi-Fi Access Point with an interactive touch dashboard to drive the rover directly from your smartphone.
* **Onboard MOSFET Weapon Trigger:**
  * Controlled via an onboard high-power MOSFET connected to an auxiliary output, letting you fire the gel blaster/airsoft gun remotely through the web interface or mid-sequence.
* **Momentum Sweep / Arc-Turn Mapping:**
  * Optimized motor control functions that utilize arc turns (one side rolling while the other is held or idle) to prevent power brownouts and combat heavy rear weight bias.
* **Wireless Web Interface:**
  * Low-latency HTTP server accessible instantly by connecting to the rover's local AP and navigating to its IP address.

## How to use

To use the rover, first connect your 2S battery pack to the power leads and flip the master power switch to boot up the system. Next, open your phone's Wi-Fi settings and connect to the network named Rover-AP using the password password123. Once connected, open your mobile browser and navigate to 192.168.4.1 to load up the control dashboard. From there, you can use the touchscreen interface to drive around manually, tap the button to launch the automated erratic combat sequence, or hit the fire button to trigger the onboard MOSFET and shoot your weapon. Whenever you need to cut everything instantly, just press the red stop button on the screen to kill the motors and disengage the gun.

## Operating Instructions

### 1. Power On
1. Connect your battery pack to the power system.
2. Flip the power switch. The ESP32 will boot up its Wi-Fi Access Point (`Rover-AP`).

### 2. Connecting Your Phone (Wi-Fi Control)
1. On your phone, open Wi-Fi settings and connect to **`Rover-AP`** (Password: `password123`).
2. Open your phone's browser and go to `192.168.4.1` to load the control dashboard.
3. Use the directional buttons to move, stop, or press the **FIRE GUN** button to trigger the onboard weapon.

---

## Why I Made It

Building standard remote-controlled cars gets boring quickly, and traditional zero-radius tank spins draw massive current spikes that cause microcontrollers to brown out—especially when dealing with a heavy rear weight distribution. 

I wanted to build an autonomous, aggressive "Roomba-style" combat rover that could sweep around corners smoothly using arc turns, handle high-current auxiliary loads like an airsoft/gel blaster gun via a MOSFET, and still give me full wireless web control from my phone. It’s been an awesome project for mastering ESP32 PWM channels, asynchronous Wi-Fi handling, and robust motor state machines.

## Wiring and connections

Bellow is a visual schematic diagram for esp32 Airsoft rover

![image](https://github.com/koray9012/Airosft-rover/blob/main/%D0%95%D0%BA%D1%80%D0%B0%D0%BD%D0%BD%D0%B0%20%D1%81%D0%BD%D0%B8%D0%BC%D0%BA%D0%B0%202027-01-01%20041643.png?raw=true)

### Pinout Breakdown

| ESP32 Pin | Component | Connected Pin / Note |
| :--- | :--- | :--- |
| **GPIO 16** | L298N Motor Driver | IN1 (Right Motor Direction) |
| **GPIO 27** | L298N Motor Driver | IN2 (Right Motor Direction) |
| **GPIO 26** | L298N Motor Driver | IN3 (Left Motor Direction) |
| **GPIO 25** | L298N Motor Driver | IN4 (Left Motor Direction) |
| **GPIO 13** | L298N Motor Driver | ENA (PWM Speed Control A) |
| **GPIO 21** | L298N Motor Driver | ENB (PWM Speed Control B) |
| **GPIO 4** | MOSFET Gate | Auxiliary Gun / Blaster Trigger |

---

## Code

The code can be found in repo: Airsoft rover code

## Bill Of Materials:

| Item | Quantity | Price (USD) | Link |
| :--- | :--- | :--- | :--- |
| Esp32 38 pins | 1 | 8.68 USD | https://www.ardboard.com/index.php?route=product/product&product_id=413 |
| L298N Motor Driver | 1 | 4.60 USD | https://elimex.bg/product/71197-kit-k2010-drayver-za-postoyannotokovi-motori |
| LoRa module | 1 | 11.17 USD  | https://www.ardboard.com/lora-ra-02-433MHz?search=Lora|
| Car Chasis | 1 | 20.93 USD | https://elimex.bg/product/84826-shasi-za-robot-4wd-s-4-motora-i-2-osnovi-kit-za-sglobqvane |
| 18650 Battery | 2 | 5.77 USD x2 = 11.54 USD | https://elimex.bg/product/85664-akumulator-3.7v-3400mah-lc18650-lava |
| Battery holder | 4 | 0.28 USD x4 = 1.12 USD | https://elimex.bg/product/77722-battery-holder-lc18650 |
| 2S BMS | 1 | 1.52 USD | https://elimex.bg/product/77415-bsmpcm-kontroler-za-zaryada-i-razryada-na-li-ion-paket-2x18650-7-4v-8-4v3a |
| Power Switch | 1 | 0.35 USD | https://elimex.bg/product/44024-switch-smrs101-1-black | 
| DC Motors | 4 | 2.27 USD x4 = 9.08 USD | https://elimex.bg/product/79622-kit-k2178-postoyannotokov-motor-za-robo-platforma |
| Lora antenna | 1 | 2.86 USD | https://www.ardboard.com/433mhz-spring-ipex-antenna?search=Lora |
| Jumper Cables | ~30 | 2.86 USD + 2.27 USD = 5.13 USD | https://elimex.bg/product/75823-komplekt-provodnitsi-40-broya-s-konektori-mazhki-zhenski-30sm AND  https://elimex.bg/product/74894-komplekt-provodnitsi-40-broya-s-konektori-mazhki-mazhki-20sm |

## Very important: The motors came with the chasis because they are a kit and also the cables arent exacly 30 bc i cut them up and soldered them 

## Video for rover (https://youtu.be/JxBgqENOSRI)
## Credits

This project uses:

KiCad

 Hack Club Macondo
