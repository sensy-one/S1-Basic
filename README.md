# Sensy-One S1 Basic

The **S1 Basic** is a presence sensor for Homey Pro and Home Assistant, with optional indoor climate and air-quality measurements.

![Sensy-One S1 Basic](assets/images/S1_Basic.jpg)

## What the S1 Basic can do

- Track up to three people with the LD2450 mmWave radar
- Keep qualified stationary targets present during unexpected radar dropouts
- Show target position, distance, and speed
- Detect presence and movement up to 6 metres
- Create three detection zones and one exclusion zone
- Measure temperature, humidity, air pressure, gas resistance, IAQ, equivalent CO2, and equivalent VOC with the optional BME688 module
- Measure true CO2, temperature, and humidity with the optional SCD40 module
- Control the WS2812 RGB LED from Homey Pro or Home Assistant
- Optionally relay Bluetooth Low Energy devices through the ESPHome Bluetooth proxy
- Receive firmware updates over Wi-Fi

Available readings and controls differ by platform and by the installed add-on's

## Getting started

You need a 5 V USB-C power supply, a 2.4 GHz Wi-Fi network and either Homey Pro or Home Assistant. Connect S1 Basic to your network before adding it to your chosen platform.

**Connect to Wi-Fi**

1. Power S1 Basic via USB-C.
2. Connect your phone or computer to the **I am Sensy!** Wi-Fi access point. It appears after approximately one minute.
3. Open `http://192.168.4.1`.
4. Select your Wi-Fi network and save its credentials.


The optional male and female rear USB-C modules provide alternative power connections. Only the bottom-facing USB-C port supports data transfer for firmware installation.

### Homey Pro

1. Install the [SENSY-ONE app](https://homey.app/en-nl/app/com.sensy-one/SENSY-ONE/) on Homey Pro.
2. Make sure S1 Basic and Homey Pro are connected to the same local network.
3. In Homey, go to Devices → + → SENSY-ONE → S1 Basic.

### Home Assistant

S1 Basic uses the ESPHome integration over your local network.

1. Open **Settings → Devices & services**.
2. Select the discovered **S1 Basic** ESPHome device.
3. Complete the setup.
4. Open the S1 Basic device page to find its readings and controls.

If the device is not discovered automatically, select **Add integration → ESPHome** and enter its local IP address.

The device name includes a unique suffix, such as **s1-basic-xxxxxx**. The LED breathes purple during initial onboarding. When Home Assistant or another ESPHome API client connects, onboarding completes and the LED turns off.

## Configure zones

### Homey Pro

Open **Settings → Apps → SENSY-ONE → App settings** in Homey. Select your sensor, draw the zones and save. Presence and target-count readings appear for each configured detection zone.

### Home Assistant

Use the official **Sensy-One Zone Editor** app to configure zones visually. You do not need to enter all polygon coordinates manually.

**Install the Zone Editor**

1. Open **Settings → Apps → App store** in Home Assistant.
2. Open the three-dot menu and select **Repositories**.
3. Add this repository:

   ```text
   https://github.com/sensy-one/home-assistant-addons
   ```

4. Search for **Sensy-One Zone Editor**.
5. Select **Install** and then **Start**.
6. Optionally enable **Show in sidebar**.

**Create your zones**

1. Open **Sensy-One Zone Editor** from Home Assistant.
2. Select your S1 Basic sensor.
3. Create your floorplan.
4. Place and rotate the sensor on the floorplan.
5. Draw Zone 1, Zone 2, Zone 3, or the Exclusion Zone.
6. Save the configuration.

The app also provides live target visualization, 2D and 3D views, and heatmap analysis. See the [Sensy-One Zone Editor repository](https://github.com/sensy-one/home-assistant-addons) for its complete guide.

Targets inside the Exclusion Zone are excluded from new radar detections. A previously held target can remain present until its holding period expires.

## Useful radar settings

In Homey, open the sensor's advanced settings. In Home Assistant, use the controls on its device page. Labels may differ by platform:

- **Detection Range** limits how far the radar should detect targets.
- **Any Movement Threshold** determines how fast a target must move before movement is detected.
- **Any Presence Delay** keeps presence active briefly after the last target disappears.
- **Radar Flip Y Axis** reverses the left and right target view for alternative mounting positions.
- **Radar Bluetooth** controls the Bluetooth function inside the LD2450. It is off by default.
- **Radar Single Target** switches the LD2450 between single-target and multi-target mode.

The presence delay only affects **Any Presence**. With the holding engine disabled, target information and **All Targets Count** return to zero when the target disappears.

## Anti-drop holding engine

The holding engine prevents presence flicker when the LD2450 temporarily loses a person who is sitting very still. Each target progresses through **Moving**, **Stationary**, and **Holding** states. Only a target that has remained stationary for the configured time is retained after a dropout.

The controls are available on the Home Assistant device page:

- **Radar Holding Engine** enables or disables anti-drop holding.
- **Radar Gate Radius** sets the allowed position change while a target qualifies for holding.
- **Radar Stationary Speed Threshold** defines when a target is considered stationary.
- **Radar Stationary Time** defines how long a target must remain stationary before it can be held.
- **Radar Dropout Hold Time** defines the maximum retention time after a dropout.

## Air-quality sensors

S1 Basic supports **one add-on at a time: BME688 or SCD40**. These modules use the same connection and cannot be installed together.

The firmware includes the entities for both module options. All BME688 and SCD40 entities are **disabled by default in Home Assistant**. Enable only the entities for the module you have installed, and leave those for the other module disabled.

Disconnect power before changing the module, then reconnect S1 Basic. Home Assistant remembers existing enabled/disabled choices, so disable the old module's entities if you switch add-ons.

### Optional BME688

The optional BME688 shows temperature, humidity, air pressure, gas resistance, IAQ, equivalent CO2, and equivalent VOC.

Equivalent CO2 and equivalent VOC are calculated air-quality estimates. They are not direct CO2 or VOC measurements. The IAQ sensor needs time to stabilize after first use or a factory reset.

Adjust the BME688 temperature offset with **BME688 Temp Offset** in Home Assistant after the device has warmed up.

### Optional SCD40

The optional SCD40 module measures true CO2, temperature, and humidity. Enable its measurement entities, temperature offset, calibration button and factory-reset button as needed on the Home Assistant device page.

For calibration, use the SCD40 controls on the device page:

1. Place the sensor in stable air with a known CO2 concentration.
2. Allow its readings to stabilize.
3. Press **SCD40 Forced Calibration**.

The SCD40 also provides a temperature offset and factory-reset button. It operates independently of the alternative BME688 add-on.

The shared **MODE | Realtime** control is also disabled by default in Home Assistant. Enable it if needed: on publishes environmental measurements as they become available; off limits each measurement to approximately one publication per minute.

## LED

**Homey Pro:** use the sensor's Flow actions in a supported SENSY-ONE app version to set LED power, colour and brightness.

**Home Assistant:**

Use **WS2812 | LED** under **Configuration** in Home Assistant to select the LED colour, brightness, or power state. The LED faces the mounting surface from the rear of the PCB.

The purple breathing effect is used during initial onboarding. Your selected LED settings are remembered after a restart.

## Bluetooth proxy

S1 Basic includes the ESPHome Bluetooth proxy, as on S1 Pro. It is off by default. Enable **BLE | Proxy** on the Home Assistant device page to use it with supported Bluetooth integrations. This is separate from **Radar Bluetooth**, which controls Bluetooth inside the LD2450 module. BLE Improv onboarding is also included, as on S1 Pro.

## Restart and reset

- **Radar Restart Module** restarts only the LD2450 radar.
- **Radar Factory Reset** resets the LD2450 settings.
- **SCD40 Factory Reset** resets the optional SCD40, when that module is installed.
- **ESP32 Restart Module** restarts the complete S1 Basic.
- **ESP32 Factory Reset** erases the device's saved settings.

After an ESP32 factory reset, complete Wi-Fi setup and configure S1 Basic again.

## Firmware update or recovery

Firmware files are available in the [latest release](https://github.com/sensy-one/S1-Basic/releases/latest).

### Home Assistant updates

Use **ESP32 | Firmware Update** on the S1 Basic device page to install an available firmware update. The device checks the S1 Basic release manifest every six hours.

Keep S1 Basic powered until the installation is complete and it reconnects.

### Web interface updates

1. Open the [latest release](https://github.com/sensy-one/S1-Basic/releases/latest) and download `S1_Basic_v1.0.0_ota.bin`.
2. Open S1 Basic's local IP address in your browser.
3. Find the firmware-upload control and select the OTA file.
4. Start the update and wait for S1 Basic to reconnect.

### USB installation or recovery

1. Open the [latest release](https://github.com/sensy-one/S1-Basic/releases/latest) and download `S1_Basic_v1.0.0_factory.bin`.
2. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge on a desktop computer.
3. Connect S1 Basic using a USB data cable and the bottom-facing USB-C port.
4. Select **Connect** and choose the S1 Basic serial port.
5. Select **Install** and choose the downloaded factory firmware file.
6. Wait until flashing and verification are complete.

ESPHome Web is used only to install the firmware file. No ESPHome setup is needed.

If no serial port appears, check that the USB cable supports data. If necessary, hold **BOOT** while connecting S1 Basic to enter download mode.

A factory installation can erase saved settings. Complete Wi-Fi setup and configure S1 Basic again afterwards.

## Troubleshooting

### S1 Basic is not discovered

- Check that S1 Basic has joined your Wi-Fi network.
- Keep Homey Pro or Home Assistant on the same local network as S1 Basic.
- In Homey, start adding **SENSY-ONE** using an app version with S1 Basic support.
- In Home Assistant, add the ESPHome integration using the device's IP address if discovery does not appear.

### Sensors or controls are missing

- In Homey, check the SENSY-ONE app version. Zone readings appear after you configure the zones; LED controls are Flow actions.
- In Home Assistant, show disabled entities and enable those belonging to the installed module.
- Only one add-on can be connected: **BME688 or SCD40**. Leave the other module's entities disabled.
- Check the module connection with power disconnected, then power S1 Basic again.

### The LED keeps breathing purple

Initial onboarding has not completed. Check the Wi-Fi connection and add S1 Basic to Home Assistant or a supported Homey app so an ESPHome API client connects.

### BME688 or SCD40 values are unknown

This is expected when the corresponding optional module is not installed. Enable only the entities for your installed add-on and allow time for the first measurements.

### Firmware update information is unavailable

S1 Basic needs internet access to retrieve the release manifest. Check that the latest GitHub release contains `manifest.json` and the OTA file referenced by it.

## Support

- [GitHub Issues](https://github.com/sensy-one/S1-Basic/issues)
- [Sensy-One Discord](https://discord.gg/TB78Wprn66)
- [SENSY-ONE app for Homey](https://homey.app/en-nl/app/com.sensy-one/SENSY-ONE/test/)

See [LICENSE](LICENSE) for the terms governing this project.
