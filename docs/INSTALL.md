# Installation – SmartBMS Touch (SSBdE32-CYD)

## From the browser (recommended)
1. Open https://www.scanlabs.it/install/cyd/ with **Chrome** or **Edge** on a computer
   (Firefox, Safari, phones and tablets are not supported).
2. Connect the board with a USB **data** cable.
3. Choose the board type and press **Install**; pick the port (usually `USB-SERIAL CH340`,
   or `CP210x` for a Node).
4. Confirm the **erase**: it is a complete installation (about 1 minute).
5. At the end choose **Connect to Wi-Fi** (all boards), select your network and type the password,
   then press **Visit device** to open the web pages.

To change the WiFi network of a board already installed, without reinstalling: press **Install**, pick
its port and use **Connect to Wi-Fi**. If the option does not appear, wait for the board to finish
starting and try again.

Without a WiFi network the board starts the access point **SmartBMS-Touch-XXXXXX** (XXXXXX = last 6 digits
of the board's MAC address): on a display scan the QR code,
otherwise connect to the access point and open http://192.168.4.1/wifi.html.

## Problems
- **The port does not appear:** install the USB driver (CH340 or CP210x), try another cable or USB port.
- **It does not connect:** hold the **BOOT** button while you press Install, release it when writing starts.
- **"Port busy":** close Arduino IDE, serial monitors and other browser tabs using the port.
- **Wrong board type:** nothing is damaged (black screen or wrong pins): install the right one.

## Updates
Installed boards update themselves over the air (firmware and web pages). A complete installation
erases settings and history; the Supporter status stays valid.
