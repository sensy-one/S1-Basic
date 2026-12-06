<a href="https://sensy-one.com/products/s1-basic"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# S1 Basic

[![Firmware](https://img.shields.io/github/v/release/sensy-one/S1-Basic?style=for-the-badge&label=firmware&color=2EA44F)](https://github.com/sensy-one/S1-Basic/releases/latest) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-ESPHome-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Homey Pro](https://img.shields.io/badge/Homey%20Pro-app-7B61FF?style=for-the-badge)](https://homey.app/a/com.sensy-one/) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

<p align="center"><img src="https://sensy-one.com/cdn/shop/files/S1Pro_orbit_case_front_view.png?width=600" alt="S1 Basic" width="220"></p>

The S1 Basic knows when someone is in the room, even when they sit still. It follows the people in the room, lets you draw your own zones and connects locally to Home Assistant and Homey Pro over Wi-Fi, without a camera.

This repository holds the firmware and the setup guide. For specifications, see the [product page](https://sensy-one.com/products/s1-basic).

## Get started

### What you need

- A 5 V USB-C power supply and a USB-C cable. They are not included.
- A 2.4 GHz Wi-Fi network and its password.
- A phone or computer with Wi-Fi, to set up the connection.
- Home Assistant with the ESPHome integration, or Homey Pro with the [SENSY-ONE app](https://homey.app/a/com.sensy-one/).
- The sensor and your Home Assistant or Homey Pro on the same local network.

### 1. Power on

1. Connect the S1 Basic to the 5 V USB-C power supply.
2. Wait until the LED breathes purple. The sensor is waiting to be set up. It keeps breathing purple until Home Assistant or Homey Pro connects to it for the first time.

### 2. Connect to your network

1. On your phone or computer, open the Wi-Fi settings and join the network **I am Sensy!**. It has no password.
2. The setup page opens by itself. If it does not, open `http://192.168.4.1` in your browser.
3. Select your 2.4 GHz network, enter the password and select **Save**.
4. Wait until **I am Sensy!** disappears. The sensor has now joined your network. Your phone or computer goes back to its usual Wi-Fi; if it does not, reconnect it.

A new sensor opens **I am Sensy!** straight away. If the sensor cannot reach its saved network for 1 minute, it opens **I am Sensy!** again, so you can enter new details.

If **I am Sensy!** never appears, the sensor is probably already connected to a network. Look for it in Home Assistant or in your router's list of connected devices.

<details>
<summary>Optional: Set up Wi-Fi over Bluetooth or USB</summary>

You can also give the sensor your Wi-Fi details with Improv, instead of the **I am Sensy!** network.

From Home Assistant over Bluetooth. Your Home Assistant needs Bluetooth or a Bluetooth proxy:

1. Power on the sensor near your Home Assistant.
2. In Home Assistant, go to **Settings > Devices & services**.
3. Under **Discovered**, find **Improv via BLE** and select **Add**.
4. Select your 2.4 GHz network, enter the password and confirm.

From a computer over USB:

1. Connect the S1 Basic to your computer with a USB-C data cable. Some cables only charge.
2. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
3. Select the Wi-Fi option, select your 2.4 GHz network, enter the password and save.

</details>

### 3. Add to Home Assistant

1. In Home Assistant, go to **Settings > Devices & services**.
2. Under **Discovered**, find the ESPHome device named **S1 Basic** followed by six characters from its MAC address, and select **Add**.
3. Confirm. Home Assistant does not ask for an encryption key, because the firmware does not use one.
4. Choose an area for the sensor and select **Finish**.
5. The LED lights up pink for 2 seconds and then switches off. This happens only on the first connection. Setup is complete.

If the sensor is not discovered, select **Add integration**, choose **ESPHome** and enter the sensor's IP address. You find the IP address in your router's list of connected devices.

The sensor appears on your network as `s1-basic-xxxxxx`, where the last six characters come from its MAC address.

### 4. Add to Homey Pro

1. Install the [SENSY-ONE app](https://homey.app/a/com.sensy-one/) on your Homey Pro.
2. Make sure the S1 Basic and Homey Pro are on the same local network.
3. Add the S1 Basic from the SENSY-ONE app.
4. The LED lights up pink for 2 seconds and then switches off. This happens only on the first connection. Setup is complete.

### 5. Draw your zones

The S1 Basic has three detection zones and one exclusion zone. Each detection zone reports its own presence, movement and target count, so your desk, sofa or bed can each trigger their own automations. Use the exclusion zone for things that move on their own, such as a fan or a curtain. The sensor ignores everything inside it.

In Home Assistant, use the [Zone Editor](https://github.com/sensy-one/home-assistant-addons). In the add-on store it is listed as **S1 Zone editor**. This is the same tool. The add-on needs Home Assistant OS or a Supervised install, and at least one floor in Home Assistant. Create floors under **Settings > Areas, labels & zones**.

Install the Zone Editor:

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section and select **Install**.
3. Select **Start** and turn on **Show in sidebar**.

Draw the zones:

1. Open **S1 Zone editor** from the sidebar, open the **Device** list and select your S1 Basic. Your S1 Basic is listed automatically. **Live Targets** shows the people it detects right now.

<details>
<summary>Optional: Place the S1 Basic on a floorplan</summary>

1. Select **Floorplan** and select a floor in the **Floor** list.
2. In the toolbar at the bottom right, select the **Walls** tool and click to place wall points. Right-click to end a wall and start a new one.
3. Select the **Sensors** tool, select your S1 Basic and click where it is mounted. Use the field-of-view handles to turn it until it faces the same way as the real sensor.
4. Select **Save** to store the floorplan.

In Floorplan view, draw zones with the **Zone polygon** tool.

</details>

2. Select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**.
3. Click on the map to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
4. Select **Save**. The zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed.
5. Walk through the room and check the result in **Live Targets**. Your zones are active.

If left and right look swapped in the Zone Editor, turn on **RADAR | Flip Y Axis** on the device page in Home Assistant, under **Configuration**.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container or Core, run the Zone Editor as a Docker container instead. Follow the Docker steps in the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository, then open `http://<docker-host-ip>:8099` in your browser.

</details>

On Homey Pro, draw your zones in the SENSY-ONE app:

1. In the Homey app, go to **Settings > Apps > SENSY-ONE > App settings**.
2. Select your S1 Basic.
3. Draw your detection zones and the exclusion zone, then save. Your zones are active.

### Optional steps

<details>
<summary>Optional: Check the holding engine</summary>

For people who sit very still, for example while reading.

A person who sits very still can briefly drop out of the radar. The holding engine keeps them present through these dropouts, so your lights stay on while you read.

1. In Home Assistant, go to **Settings > Devices & services > ESPHome** and select the S1 Basic. On Homey Pro, open the sensor's settings.
2. Check that **RADAR | Holding Engine** under **Configuration** is on. It is on by default.

</details>

<details>
<summary>Optional: Set up the CO₂ or BME688 add-on</summary>

Only if you fitted the S1 BME688 Add-on or the [S1-E1 CO₂ Add-on](https://sensy-one.com/products/s1-pro-co-add-on-1) (SCD40).

These steps are for Home Assistant. Fit one add-on at a time.

1. Disconnect power, fit the add-on and power the sensor again.
2. In Home Assistant, go to **Settings > Devices & services > ESPHome** and select the S1 Basic.
3. The add-on entities are disabled until you turn them on, so they are hidden. Select **+N entities not shown** to list them.
4. Turn on the entities for your add-on only (**BME688** or **SCD40**): select each one, open its settings (cog icon), turn on **Enabled** and select **Update**. Leave the other add-on's entities disabled.

With the BME688 add-on, give it time to learn the room. Its IAQ reading is reliable once **BME688 IAQ Accuracy** reads **Calibrated**.

To calibrate the SCD40 add-on by hand, do this once:

1. On the device page, turn on **SCD40 | Forced Calibration** in the same way. It is hidden by default.
2. Place the sensor in fresh outdoor air or by a wide-open window, away from people.
3. Wait a few minutes for the readings to settle.
4. Select **SCD40 | Forced Calibration**.

</details>

<details>
<summary>Optional: Turn on the Bluetooth proxy</summary>

For Home Assistant, if you want it to reach Bluetooth devices near the sensor.

1. In Home Assistant, go to **Settings > Devices & services > ESPHome** and select the S1 Basic.
2. Turn on **BLE | Proxy** under **Configuration**. It is off by default.

</details>

## Firmware updates

> [!WARNING]
> Keep the S1 Basic powered until it has restarted on the new firmware.

New firmware is published on the [Releases page](https://github.com/sensy-one/S1-Basic/releases). Every release contains `manifest.json` and files ending in `.ota.bin` and `.factory.bin`.

### Update in Home Assistant

The S1 Basic checks GitHub for a new release every 6 hours, so it needs internet access.

1. When an update is available, Home Assistant shows it under **Settings > Updates** and on the device page as **ESP32 | Firmware Update**.
2. Select the update and then **Update**. Nothing is installed until you do.
3. Wait until the sensor restarts. **ESP32 | Firmware Update** on the device page now shows the new version.

### Other ways to update

<details>
<summary>Optional: Update by hand from the web page</summary>

1. Download the file ending in `.ota.bin` from the [latest release](https://github.com/sensy-one/S1-Basic/releases/latest).
2. Open the sensor's web page: in Home Assistant, go to **Settings > Devices & services > ESPHome**, select the S1 Basic and select **Visit**, or open `http://<sensor-ip>` in your browser. You find the IP address in your router's list of connected devices. Home Assistant shows it too.
3. Under **OTA Update**, choose the file and select **Update**.
4. Wait until the sensor restarts. If the page stops responding, refresh it. In Home Assistant, **ESP32 | Firmware Update** on the device page now shows the new version.

</details>

<details>
<summary>Optional: Recover or update over USB</summary>

> [!CAUTION]
> A factory install can erase saved settings, including your zones.

Use this if the sensor no longer starts or cannot be reached over Wi-Fi.

1. Download the file ending in `.factory.bin` from the [latest release](https://github.com/sensy-one/S1-Basic/releases/latest).
2. Connect the S1 Basic to your computer with a USB-C data cable. Some cables only charge.
3. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
4. Select **Install**, choose the `.factory.bin` file and wait until it finishes.
5. Disconnect the USB-C data cable and connect the S1 Basic to its 5 V USB-C power supply again.
6. Set up Wi-Fi again as in [step 2](#2-connect-to-your-network).

You do not need an ESPHome setup for this. ESPHome Web is only used to write the file.

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com) · [Licence](LICENSE)
