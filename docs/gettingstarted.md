## Base Setup: Installing MainsailOS and Connecting Your First Printer

This initial setup guide covers how to flash MainsailOS onto a Raspberry Pi 3B using a Mac with Raspberry Pi Imager, compile Klipper firmware for a BigTreeTech SKR Mini E3 V2.0 motherboard, and link the printer to the web dashboard.

---

### Part 1: Flashing MainsailOS via Raspberry Pi Imager (Mac)

1. Download and install **Raspberry Pi Imager** for macOS from the official Raspberry Pi website.
2. Insert your microSD card into your Mac.
3. Open Raspberry Pi Imager and configure the settings:
   * **Raspberry Pi Device:** Raspberry Pi 3B
   * **Operating System:** Click *Choose OS* -> *Other specific-purpose OS* -> *3D Printing* -> *MainsailOS* -> Select the recommended version.
   * **Storage:** Select your microSD card.
4. Click **Next**. When asked to apply OS customization settings, choose **Edit Settings**:
   * Under the **General** tab, set your desired username and password.
   * Configure your Wi-Fi SSID and password so the Pi connects to your network automatically.
   * Under the **Services** tab, check **Enable SSH** and select *Use password authentication*.
5. Save the settings and click **Yes** to begin writing and verifying the OS card. Eject it when finished and insert it into your Raspberry Pi 3B.

---

### Part 2: Compiling Klipper Firmware

1. Turn on your Raspberry Pi, wait a couple minutes for pi to setup, open your Mac terminal, and SSH into it:
```bash
   ssh username@<your_pi_ip_or_hostname>
## Part 2: Compiling the Firmware
 
1. Navigate to the Klipper directory:
```bash
   cd ~/klipper
```
 
2. Open the firmware compilation configuration interface:
```bash
   make menuconfig
```
 
3. Configure these options exactly as shown:
   - **Micro-controller Architecture:** STMicroelectronics STM32
   - **Processor model:** STM32F103
   - **Bootloader offset:** 28KiB bootloader
   - **Clock Reference:** 8 MHz crystal
   - **Communication interface:** USB (on PA11/PA12)
   - **[X] Enable extra low-level configuration options** (Press Spacebar to select)
   - **GPIO pins to set at micro-controller startup:** `!PA14`
4. Press `Q` then `Y` to save your changes and exit the interface.
5. Compile the firmware file:
```bash
   make
```
 
6. Once finished, type `exit` to close the SSH session.
---
 
## Part 3: Transferring and Flashing the Motherboard
 
1. Open a fresh terminal window on your Mac (local environment) and copy the compiled `klipper.bin` file onto your Mac desktop:
```bash
   scp username@<your_pi_ip_or_hostname>:~/klipper/out/klipper.bin ~/Desktop/
```
 
2. Insert a separate microSD card meant for the printer into your Mac. Open **Disk Utility**, select the card, click **Erase**, and format it to **MS-DOS (FAT)** with the Scheme set to **Master Boot Record**.
3. Drag `klipper.bin` from your desktop onto the formatted SD card and rename it exactly to:
```
   firmware.bin
``` 
4. Safely eject the card from your Mac. Turn your printer completely **OFF** and unplug any USB connections to the Pi.
5. Insert the microSD card into your **SKR Mini E3 V2.0** slot and turn the printer **ON**.
6. Wait **30 to 45 seconds**. The screen will stay blank and solid blue while the motherboard updates its chip.
 
---
 
## Part 4: Connecting the Printer to Mainsail
 
1. Insert the card back into the printer. Power on both the printer and the Raspberry Pi. Connect them together using a **Mini-USB data cable**.
2. SSH back into your Pi and find the unique USB connection serial ID:
```bash
   ls /dev/serial/by-id/
```
 
3. Copy the string outputted by the terminal. It should look like this:
```
   usb-Klipper_randomletters 
```
 
4. Open a web browser on your Mac and type your Pi's IP address or hostname into the address bar to open the Mainsail interface (e.g., `http://raspberrypithree.local`).
5. Click on the **Machine** (wrench/gears icon) tab in the left sidebar menu.
6. Create a new file or edit the existing configuration file and name it exactly: `printer.cfg`.
7. Paste the baseline setup block for your mainboard from the [configs folder](configs):
   - Baseline configuration: <https://github.com/Klipper3d/klipper/blob/master/config/generic-bigtreetech-skr-mini-e3-v2.0.cfg>
8. At the very top of your `printer.cfg` file, add this line to make mainsail interface work with your printer:
```
   [include mainsail.cfg]
```
 
9. Scroll down to the `[mcu]` block and replace the path with your serial ID:
```
   [mcu]
   serial: /dev/serial/usb-string
```
 
10. Click **Save & Restart** in the top-right corner of Mainsail. The application interface will connect, clear out any red error codes, and display your active printer temperature graphs.
 

