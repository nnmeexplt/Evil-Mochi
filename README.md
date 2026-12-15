<div align="center">

<img width="795" height="247" alt="bannerCOMPsmaller" src="https://github.com/user-attachments/assets/96aef791-8533-4de7-a165-b820b6b6aa80" />


  <br/>
  <br/>

  <p align="center">
    <a href="https://github.com/nnmeexplt/evil-mochi"><img src="https://img.shields.io/static/v1?label=nnmeexplt&message=Evil-Mochi&color=880808&logo=github"/></a>
    <a href="https://github.com/nnmeexplt"><img src="https://img.shields.io/badge/Profile-333333?logo=refinedgithub&logoColor=black"/></a>
    <a href="https://espressif.com/en/products/socs/esp32-c3"><img src="https://img.shields.io/badge/ESP32-Offensive%20%2B%20Defensive-880808?logo=espressif"/></a>
  </p>

  <p align="center">
    <a href="https://tiktok.com/@nnme.dev"><img src="https://img.shields.io/badge/TikTok-000000?style=flat&logo=tiktok&logoColor=white"/></a>
    <a href="https://nnmestore.pages.dev"><img src="https://img.shields.io/badge/Portfolio-880808?logo=googlechrome&logoColor=black"/></a>
    <a href="https://github.com/nnmeexplt/blood-radar"><img src="https://img.shields.io/badge/Blood Radar-333333?logo=openstreetmap&logoColor=black"/></a>
  </p>

</div>

&nbsp;
<!-- About this Project -->
# ABOUT THIS PROJECT
Evil Mochi is a custom firmware originally built for the ESP32-C3, targeting wireless tools, security testing, and general-purpose hardware utilities. It features Wi-Fi, Bluetooth, IR, and ESP-NOW Chat, alongside built-in games and a 128×64 I²C OLED display for an intuitive interface.

It has since grown into a multi-board project, now supporting multiple boards with builds for all **ESP32-C3**,<br>**ESP32-WROOM**, and **ESP32-S3** dev boards.

Combining offensive and defensive capabilities, Evil Mochi provides an accessible platform for enthusiasts, developers, and security researchers to explore wireless technologies, experiment with hardware, and test security configurations in controlled environments.

Beyond its technical features, Evil Mochi has a distinctive visual identity through its custom animated Mochi companion. When idle, Mochi displays expressive animations and changing moods, bringing personality to the interface and making the overall experience more engaging.

> [!NOTE]
> Developed and tested on the **ESP32-C3 SuperMini & ESP32-WROOM**, but should work on any of the boards mentioned

<div>&nbsp;</div>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="images/1.jpg" alt="" width="100%">
    </td>
    <td align="center" width="50%">
      <img src="images/2.jpg" alt="" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="images/3.jpg" alt="" width="100%">
    </td>
    <td align="center" width="50%">
      <img src="images/4.jpg" alt="" width="100%">
    </td>
  </tr>
</table>

<div>&nbsp;</div>

<p align="center">
    <img src="https://img.shields.io/badge/Wi Fi-880808?style=flat&logo=antenna&logoColor=white"/>
    <img src="https://img.shields.io/badge/Bluetooth-880808?style=flat&logo=antenna&logoColor=white"/>
    <img src="https://img.shields.io/badge/Infrared-880808?style=flat&logo=antenna&logoColor=white"/>
    <img src="https://img.shields.io/badge/Chat-880808?style=flat&logo=antenna&logoColor=white"/>
    <img src="https://img.shields.io/badge/Games-880808?style=flat&logo=antenna&logoColor=white"/>
  
</p>

## 📌 Features & Functionality
<details>
<summary><strong>📡 WI-FI</strong></summary>
  
| Tool | Description |
|------|-------------|
| Wi-Fi Scan | Full AP scan with SSID, BSSID, RSSI, and Channel |
| Deauth Flood | Floods every nearby AP scanned with deauth packets |
| Deauth AP | Scan for nearby networks and deauth only one selected AP |
| Deauth Client | Scan for nearby networks, pick an access point, then multi-select specific clients |
| Deauth Evade | A more advanced deauth method that gets past basic router filters and "deauth immunity" |
| Auth Flood | Fills up the router's client table so legitimate devices are prevented from connecting |
| Karma Attack | Captures Wi-Fi probe requests and broadcasts a spoofed AP with that SSID to force auto-connects |
| Rogue AP | Features 5 well known HTML login pages, and you can edit Wi-Fi portal SSID |
| Evil Twin | Scans for nearby networks, pick an access point then select HTML page |
| Station Sniffer | Captures probe requests and data frames to see nearby phones/clients |
| Beacon Spam | floods the surrounding area with fake SSIDs |
| Packet Analyzer | Real-time live graph across all 16 channels |
| Guardian | Monitors for Wi-Fi attacks (Deauth floods, Beacon floods, Probe floods) and alerts you in real time |

</details>

<details>
<summary><strong>🔵 BLUETOOTH</strong></summary>
  
| Tool | Description |
|------|-------------|
| BLE Scan | Lists nearby BLE devices, names, and RSSI |
| Beacon Spam | Floods the surrounding area with fake Bluetooth SSIDs ( probably the most optimized for the ESP32-C3 around ) |
| Android Spam | Broadcasts FastPair payloads displaying unwanted pairing requests or action modals |
| Bad BLE | 20 Highly optimized payloads for Android and Windows ( + you can edit pairing beacon name as well ) |
| BLE Radar | Tracks nearby BLE devices and shows device name, MAC address, RSSI, visual proximity meter, and total times seen |

> **BLE Radar Distance**
> - **Nearby** → 0–3 m
> - **Moderate** → 3–8 m
> - **Very Far** → 10–30 m
> - **Extreme** → unkonwn 

</details>

<details>
<summary><strong>📺 INFRARED</strong></summary>
  
| Tool | Description |
|------|-------------|
| TVBG EU | Turn off almost any EU TV, Featuring 140 EU codes with custom power icon fill animation |
| TVBG NA | Turn off almost any NA TV, Featuring 137 NA codes with custom power icon fill animation |
| IR Jammer | Overloads IR receivers with continuous pulses, blocking valid remote commands. |
| Universal | Universal IRBGONE specific for ACs, Audios, Fans, Leds, Projectors, and TVs |
| TV Remote | (VOL, CH, MUTE, D-pad) for almost all TV brands in both EU and NA regions. |

> **Universal Code database: AC (276), AUDIO (364), FAN (2), LED (2), PROJECTOR (70), TV (222) models**                                                       

</details>

<details>
<summary><strong>💬 P2P CHAT</strong></summary>
  
| Tool | Description |
|------|-------------|
| Find Devices | Scan for nearby Evil Mochi devices and start a direct P2P chat connection |
| Inbox | View your message conversations, and unread messages from other devices and reply as well |
| Settings | Configure your P2P chat identity and check wireless details and protocol info |

</details>

<details>
<summary><strong>👾 IDLE MOCHI</strong></summary>
  
| Tool | Description |
|------|-------------|
| Idle Mochi | Gets you back to mochi standby |
> **After 45-seconds its enters automatically to idle Mochi anyway**

> ***More features, styles and settings coming soon***

</details>

<details>
<summary><strong>🕹️ GAMES</strong></summary>
  
| Tool | Description |
|------|-------------|
| Snake | (G)old school nokia game |
| Flappy | that stupid ass flying bird |
| Dino | classic no internet chrome browser dino game |
| CarJack | endless lane dodging game, gets faster the longer you drive |
| BBreaker | brick breaker game, pure arcade nostalgia |
> **More games will come soon.**

</details>


<details>
<summary><strong>⚙️ CONFIG</strong></summary>
  
| Tool | Description |
|------|-------------|
| LED Status | Configure how bright you want your led indicator from 0 to 100% |
| Invert Colors | Inverts the colors displayed on the screen, turning each color into its opposite |
| Interface | 4 UI's themes for the Main Menu and 2 variations for the Sub-Menu as well |
| Brightness | Adjusts how bright or dim your want your screen to appear |
| Temperature | Shows live the ESP's temperature in °C and °F |
| Storage | Tracks live flash storage space, free ram available, and active CPU clock speed |
| Restart | Restart the device if you can't reach the physical RST button |
| Wipe Data | Completely wipes data saved to NVS partition like settings,scores,etc |
> **Everything is saved to NVS so its not lost after a reboot.**

</details>

##### ⚠️ Some features may violate local laws. Use at your own risk.

## 🛠️ Hardware Required
- **ESP32-C3/WROOM/S3** – Main microcontroller with Wi-Fi and Bluetooth (Any ESP32-WROOM/C3/S3 dev board should work)
- **DISPLAY** – 0.96" I2C OLED display 128x64 (SSD1306)
- **IR LED Trasmitter** – Either a generic IR trasmitter module or separate IR LEDs wired according to the schematic schematic below
- **STATUS LED + 1x150Ω resistor** – Any red,green,blue led will work properly
- **3x BUTTONS** – Any push button will do the job
- **Resistors 3x10Ω/1x150Ω** – (Optional, needed only if you are following my IR schematic)
- **transistors 1x NPN BJT** – (Optional, needed only if you are following my IR schematic)
>
> Battery Components (Not neccessarily unless you are following my IR diagram or you simply want it)
> 
- **Li Po 3.7V Battery** – Over 1k mAh if you dont want to change the resistor from the tp4056
- **SWITCH** – Any on/off switch will work
- **TP4056** – Make sure you get the charging module with battery protection which has 6 pads
- **MT3608** – DC-DC Step-Up (Boost) Converter
- **Alternatively, use a single module that integrates both as shown in my schematic below.**
> [!WARNING]
> If you are gonna charge a battery under 1000mAh please make sure to change the resistor with the appropiate value.

## 🔗 Connections Pinout      

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/450c3a54-0772-4018-a280-07c64c6f11ed">
        <img src="https://github.com/user-attachments/assets/450c3a54-0772-4018-a280-07c64c6f11ed"
             alt="ESP32-C3 DEV BOARDS"
             width="400"
             height="250"
             style="object-fit: contain; border: 1px solid #ccc; border-radius: 8px;">
      </a>
      <p><b><i>ESP32-C3 DEV BOARDS</i></b></p>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/4af1f58c-347f-43f6-9b7d-53261a73687c">
        <img src="https://github.com/user-attachments/assets/4af1f58c-347f-43f6-9b7d-53261a73687c"
             alt="ESP32-S3 BOARDS"
             width="400"
             height="250"
             style="object-fit: contain; border: 1px solid #ccc; border-radius: 8px;">
      </a>
      <p><b><i>ESP32-S3 DEV BOARDS</i></b></p>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/131e987a-12e8-4fe5-b5e2-f65cdc238347">
        <img src="https://github.com/user-attachments/assets/131e987a-12e8-4fe5-b5e2-f65cdc238347"
             alt="ESP32 DEV BOARDS"
             width="400"
             height="250"
             style="object-fit: contain; border: 1px solid #ccc; border-radius: 8px;">
      </a>
      <p><b><i>ESP32 DEV BOARDS</i></b></p>
    </td>
  </tr>
</table>

<br>

**ESP32-C3 DEV BOARDS**
<table align="left">
  <thead>
    <tr>
      <th colspan="2" align="left">• DISPLAY</th>
    </tr>
    <tr>
      <th align="left">Component</th>
      <th align="left">Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>VCC</strong></td>
      <td>3.3V</td>
    </tr>
    <tr>
      <td><strong>GND</strong></td>
      <td>GND</td>
    </tr>
    <tr>
      <td><strong>SDA</strong></td>
      <td>GPIO 8</td>
    </tr>
    <tr>
      <td><strong>SCL</strong></td>
      <td>GPIO 9</td>
    </tr>
    <tr>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>
<table align="left">
  <thead>
    <tr>
      <th colspan="2" align="left">• OTHERS</th>
    </tr>
    <tr>
      <th align="left">Component</th>
      <th align="left">Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>IR LED</strong></td>
      <td>GPIO 4</td>
    </tr>
    <tr>
      <td><strong>Status LED</strong></td>
      <td>GPIO 3 (150Ω resistor)</td>
    </tr>
    <tr>
      <td><strong>Button UP</strong></td>
      <td>GPIO 2</td>
    </tr>
    <tr>
      <td><strong>Button OK</strong></td>
      <td>GPIO 1</td>
    </tr>
    <tr>
      <td><strong>Button DOWN</strong></td>
      <td>GPIO 0</td>
    </tr>
  </tbody>
</table>
<br clear="left"/>


**ESP32 DEV BOARDS**
<table align="left">
  <thead>
    <tr>
      <th colspan="2" align="left">• DISPLAY</th>
    </tr>
    <tr>
      <th align="left">Component</th>
      <th align="left">Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>VCC</strong></td>
      <td>3.3V</td>
    </tr>
    <tr>
      <td><strong>GND</strong></td>
      <td>GND</td>
    </tr>
    <tr>
      <td><strong>SDA</strong></td>
      <td>GPIO 21</td>
    </tr>
    <tr>
      <td><strong>SCL</strong></td>
      <td>GPIO 22</td>
    </tr>
    <tr>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>
<table align="left">
  <thead>
    <tr>
      <th colspan="2" align="left">• OTHERS</th>
    </tr>
    <tr>
      <th align="left">Component</th>
      <th align="left">Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>IR LED</strong></td>
      <td>GPIO 16</td>
    </tr>
    <tr>
      <td><strong>Status LED</strong></td>
      <td>GPIO 2 (150Ω resistor)</td>
    </tr>
    <tr>
      <td><strong>Button UP</strong></td>
      <td>GPIO 4</td>
    </tr>
    <tr>
      <td><strong>Button OK</strong></td>
      <td>GPIO 18</td>
    </tr>
    <tr>
      <td><strong>Button DOWN</strong></td>
      <td>GPIO 5</td>
    </tr>
  </tbody>
</table>
<br clear="left"/>


**ESP32-S3 DEV BOARDS**
<table align="left">
  <thead>
    <tr>
      <th colspan="2" align="left">• DISPLAY</th>
    </tr>
    <tr>
      <th align="left">Component</th>
      <th align="left">Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>VCC</strong></td>
      <td>3.3V</td>
    </tr>
    <tr>
      <td><strong>GND</strong></td>
      <td>GND</td>
    </tr>
    <tr>
      <td><strong>SDA</strong></td>
      <td>GPIO 8</td>
    </tr>
    <tr>
      <td><strong>SCL</strong></td>
      <td>GPIO 9</td>
    </tr>
    <tr>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>
<table align="left">
  <thead>
    <tr>
      <th colspan="2" align="left">• OTHERS</th>
    </tr>
    <tr>
      <th align="left">Component</th>
      <th align="left">Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>IR LED</strong></td>
      <td>GPIO 16</td>
    </tr>
    <tr>
      <td><strong>Status LED</strong></td>
      <td>GPIO 13 (150Ω resistor)</td>
    </tr>
    <tr>
      <td><strong>Button UP</strong></td>
      <td>GPIO 4</td>
    </tr>
    <tr>
      <td><strong>Button OK</strong></td>
      <td>GPIO 10</td>
    </tr>
    <tr>
      <td><strong>Button DOWN</strong></td>
      <td>GPIO 5</td>
    </tr>
  </tbody>
</table>
<br clear="left"/>

### • Battery (Aditional) 
| Component | Connects to | 
| :--- | :--- | 
| **Battery (+)** | Switch / Leg 1 | 
| **Switch / Leg 2** | TP4056 BAT+ |
| **Battery (−)** | TP4056 BAT− |
| **TP4056 OUT+** | Booster IN+ |  
| **TP4056 OUT−** | Booster IN− |
| **Booster OUT+ (5V)** | ESP32 5V / VIN |
| **Booster OUT− (GND)** | ESP32 GND |

**Neccessary only if you are gonna follow my schematic.**

## 🚀 Installation & Flashing

### Via My Web Flasher (Easy)

<a href="https://evilmochiflasher.pages.dev" style="text-decoration: none; display: inline-block;">
  <div style="border: 1px solid #30363d; border-radius: 8px; padding: 12px; display: inline-block; background-color: #0d1117;">
    <img src="https://github.com/user-attachments/assets/253f2abc-6a68-403d-844c-fc016da45a75" width="700" alt="Evil-Mochi Flasher" style="border-radius: 4px; display: block;">
  </div>
</a>


I've created a webflasher to make it super easy for you to flash my firmware
- Visit [Evil-Mochi Flasher](https://evilmochiflasher.pages.dev) or click the **image**
- Press `Install Firmware` and flash it, thats all
- Good luck, Have fun.

### Flashing via binary files..
- Download the appropiate `.bin` file from the releases
- Use any flasher of your choice
- Upload at 0x0 and flash

> [!TIP]
> **After installing, go to **CONFIG → WIPE DATA** and select it once to start fresh.**

## 📩 Contact
- Portfolio: [nnmestore](https://nnmestore.pages.dev) 
- Tiktok:  [@nnme.dev](https://tiktok.com/@nnme.dev)
- Email:   nonametester@proton.me
 
## 🌟 Support 
- 💬 Found a bug or have a feature request? Open an [Issue](https://github.com/nnmeexplt/evil-mochi/issues) or dm me directly on [Here](https://tiktok.com/@nnme.dev)
- ⭐ Like the project? a star on the repo will make a big difference.
- 🤝 Want to see more projects like this? Drop a follow, it means a lot and keeps me motivated.
- ☕ You can support me with a [Coffe here](https://ko-fi.com/nnmedev), appreciate it🙌.

**Special thanks to the open-source pentesting community for protocol research and payload inspiration.**

> This project is intended for **educational and research purposes only.** Users are fully responsible for any misuse.
