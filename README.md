# NFC Business Card - PCB

A business card that lights up when tapped by a smartphone, powered entirely by the phone's NFC radio field.

## Features
- **No Battery Required:** Harvests energy directly from a smartphone's NFC scanner.
- **Customizable Aesthetic:** Change the corresponding copper layers and masking for your own designs!
- **Visual Feedback:** 4 onboard LEDs glow faintly when the card is tapped.
- **Passive NFC:** Built around the NXP NT3H1101 chip for contactless data transfer.

## Hardware

- **Form Factor:** Credit card standard (85.6mm x 54mm), 2-layer PCB
- **NFC Chip:** NXP NT3H1101W0FHKH (XQFN-8)
- **Antenna:** 4-turn etched rectangular copper coil (13.56 MHz)
- **Energy Harvesting:** 220nF storage capacitor (0603)
- **LEDs:** 4x Low VF Warm White LEDs (0603) 
- **Current Limiting:** 4x 220Ω resistors (0603)
- **Power Routing:** 2x 0Ω jumper resistors (0603)
- **PCB Finish:** Black Soldermask + ENIG (Gold) for exposed copper aesthetic

## Bill of Materials (BOM)

| Designator | Value / Description | LCSC Part # |
| :--- | :--- | :--- |
| **U1** | NT3H1101W0FHKH NFC IC (XQFN-8) | C73156 |
| **R6, R5** | 0Ω Zero-ohm Jumper Resistors (0603) | C95177 |
| **C1** | 220nF (0.22uF) Capacitor (0603) | C64705 |
| **U2, U3, U4, U5** | Low VF Warm White LED (0603) | C965810|
| **R1, R2, R3, R4** | 220Ω Resistor (0603) | C2907014 |

## Firmware

1. Download the **"NFC Tools"** app (available on iOS and Android).
2. Tap your assembled PCB business card against the back of your phone.
3. In the app, go to **Write** -> **Add a record** -> **URL**.
4. Input your desired link (e.g., GitHub).
5. Tap **Write** and hold your phone against the card again until it says "Success".
6. Go impress people with your contactless business card!

## Schematic
![image](https://cdn.hackclub.com/019f726a-084d-70ad-9670-17651e47a374/paste-1784330979171.png)

## PCB

Front Of The PCB

![image](https://cdn.hackclub.com/019f7260-d778-7791-b54d-f0486a709795/paste-1784330376615.png)


Back Of The PCB

![image](https://cdn.hackclub.com/019f7268-20b0-78fe-99f1-fc44ad092696/paste-1784330854098.png)