GridWatcher v0.3

An AC grid monitor that watches mains power fluctuations and tries to predict blackouts 20 to 60 seconds before the power actually cuts out, sending an alert over 4G LTE. Built for **Hack Club Fallen** (Maker Faire Shenzhen, Dec 2026).

3D Top Render <img width="1145" height="732" alt="image" src="https://github.com/user-attachments/assets/b62183c7-7223-4b8e-a003-e7ff406bfaf0" />



**Author:** Kyle Mason Richter (`@fuelled` on Hack Club Slack / `kylerichter36-coder` on GitHub)  
**BOM:** [bom.csv](bom.csv)  
**3D CAD Assembly:** [GriDwatcher_china_v0.3.step](Hardware/GridWatcher_v0.3/GriDwatcher_china_v0.3.step)

---

## Why I made this

Living in South Africa, the power grid is pretty broken. Between load shedding, cable theft, and random breaker trips, the power cuts out all the time with no warning. That ruins PCs, power supplies, and leaves you stuck in the dark.

Most power monitors only tell you *after* the power is already gone. Before a grid or feeder actually collapses, there are usually small warning signs like frequency jitter and voltage sags. I wanted to build something that catches those dips early and gives you 20 to 60 seconds to save your work or shut things down before it goes completely dead.

---

## How you use it

1. **Plug it in:** You plug it into a normal wall outlet (100-240V AC) or wire it by your DB board. It has a 1A fuse and a varistor on the input for surge protection.
2. **Stays online on its own:** It uses a Hi-Link 5V power supply to run the board and charge a 1S LiPo battery. The SIMCom A7670E 4G modem connects straight to cell towers, so it doesn't need Wi-Fi (which dies anyway when the power goes out).
3. **Watches the power:** The BL0939 metering chip reads the AC voltage, current, and frequency and sends it to the ESP32-S3.
4. **Sends alerts:** If the ESP32 sees the voltage or frequency starting to drop in a way that looks like an outage, it sends an SMS and MQTT alert to your phone.
5. **Battery backup:** When the mains power finally cuts out, the battery takes over without rebooting the board so it can finish sending the alert and save the last 60 seconds of data to the 1GB SD-NAND chip.

---

## 3D Assembly & PCB

The board is a 2-layer PCB (113.40 x 69.22 mm) that fits inside a 3D-printed wall case.

3D CAD Assembly Model <img width="1341" height="887" alt="image" src="https://github.com/user-attachments/assets/18cbd0f0-b088-4748-8541-7989cb528141" />


### Schematic

![10-Block Schematic Diagram](docs/schematic_10blocks.png)

### PCB Layout

![KiCad PCB Routing](docs/pcb_routing.png)

---

## Bill of Materials (BOM)

All the parts, links, and prices are in [bom.csv](bom.csv).

| Category | Description | Sourcing | Cost (USD) | Cost (ZAR) |
| :--- | :--- | :--- | :---: | :---: |
| **JLCPCB SMT Order** | 2 Assembled PCBAs (Top SMT) + 5 Bare 2-Layer PCBs + Courier Delivery | JLCPCB | $331.35 | R 5,964.30 |
| **Micro Robotics Order** | Hi-Link 10W SMPS (x2), 1A Glass Fuses, RAM Delivery | Micro Robotics SA | $19.29 | R 347.22 |
| **LCSC Consolidated** | ZMPT101K Transformers (x2), 10D471K Varistors (x2), Eaton 5x20mm PCB Clips (x4), JST Header (x2) | LCSC (Combined) | $6.42 | R 115.56 |
| **Diagnostic Tool** | FNIRSI DSO153 Pocket Mini-Oscilloscope (Takealot SA) | Takealot | $65.30 | R 1,175.00 |
| **Self-Owned ($0)** | 1S 3.7V Li-ion battery, 3D printed enclosure, pogo jig, soldering tools | Reused | $0.00 | R 0.00 |
| **Total Project Funding** | **Hack Club Grant Funding Request** | **HCB Card** | **$422.36** | **R 7,602.48** |

---

## Firmware & Existing Code

I already have some of the code written, including the FreeRTOS task skeleton in [firmware/firmware.ino](firmware/firmware.ino), the compiled Random Forest model in [firmware/grid_model.h](firmware/grid_model.h), and the Python ML trainer in [windows_trainer/](windows_trainer/).

I can't finish or test the hardware-level firmware yet because I don't have the physical board in front of me, and I can't do anything until I see the board and prove the hardware works first. Once I have it on my desk and check the power rails and signals with the oscilloscope, here is how I plan to finish coding it:

* **FreeRTOS tasks:** I'll split the code into separate tasks on the ESP32-S3 so reading the power chip, running the prediction math, and talking to the 4G modem don't block each other.
* **BL0939 metering (UART):** Read RMS voltage, current, and line frequency over UART and calibrate the values against a multimeter.
* **Prediction (`grid_model.h`):** Keep a rolling buffer of the last 10 to 30 seconds of voltage/frequency changes and run them through the exported Random Forest model to get a blackout risk percentage.
* **4G LTE alerts (SIMCom A7670E):** Send AT commands over the level-shifted UART to push MQTT data and send an SMS when the risk goes over 70% or the power drops.
* **SD-NAND logging (SDMMC):** Save the raw waveform data around any trip or blackout event onto the 1GB SD-NAND chip.
* **Battery & power (`MAX17048` + `BQ24074`):** Check battery percentage over I2C and read the charger status pin so the board knows when it's running on mains vs battery.
