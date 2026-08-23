Welcome to the ha-ef-ble wiki!

This page is made to help you to connect your HA to EcoFlow BLE device and do whatever you want.

**NOTICE**: this integration utilizes Bluetooth LE of the EF device, which is supporting just one
connection at a time - so if you want to manage the device through BLE from your phone, you will
need to disable this device in HA for that and later re-enable it to continue to collect data. It's
an internal EF device limitation, so not much to do here...

## WARNING: Support & Warranty

Sorry, limited support and no warranty - you on your own and I take no responsibility for any of
your actions. We all grown-ups here and know that we deal with quite dangerous voltages and storage
devices that could injure or cause death. So make sure you know what you doing for each and every
step - otherwise you can't use the provided information in this repository or integration.

In case you see some issues with your device after using this integration - ecoflow support could
be unable to help you. Author of the integration is not connected to EcoFlow anyhow and they can't
support anything you will find here.

## Configuration

Install the integration as custom_component and it will automatically find the supported devices.
If it did not find anything - you can try to add device manually, just go to HA integrations, click
"Add Integration" button and select "EcoFlow BLE (Unofficial)". It will show you menu where you can
select the device and provide/find your EcoFlow UserID there.

The helper allows you to quickly find your user ID by requesting your login/password - they are not
stored in the configuration and used once just to send a request to ecoflow API to receive back your
ID. In case it doesn't work, you can also use this tool https://gnox.github.io/user_id. If you don't 
trust either of these implementations - you can always find it by hand, see the next section.

### Finding User ID Manually

> [!NOTE]
> The first web option not work anymore, see issue [#130](https://github.com/rabits/ha-ef-ble/issues/130)
> for an updated guide.

Two ways to find your UserID - it's sent to device when you bind it to your EcoFlow account and
becomes integral part of the authentication mechanism, but usually user don't see it. It's only
visible through:
* By log in to ecoflow site: go to https://us.ecoflow.com/ , open dev console of your browser (press
  F12) and switch to "Network" tab. Then login and find POST to https://api-a.ecoflow.com/auth/login.
  The response contains json, which have data.user.userId field string.
   ![api_get_userId](https://github.com/user-attachments/assets/dd8edcbc-7da6-4556-a5f6-bf7b19b74a73)
* If you have root on your device with ef app and have a courage to figure it out no matter what, you can get the info from `efmmkv` encrypted db of the ecoflow android application. Please follow the https://github.com/rabits/ha-ef-ble/issues/86 description (thanks to @kotori2).


After configuration device will be added and you can use it.

## Additional help

Besides general Issues you can use [this Home Assistant community thread](https://community.home-assistant.io/t/ecoflow-ble-unofficial/774794) to ask for questions or if you want to find some useful workaround.

## FAQ

### **I frequently see that device is disconnected or log shows alot of exceptions about CRC/padding**

> [!IMPORTANT]
> **Using an ESPHome Bluetooth proxy with WiFi on 2026.8.0 or newer? Check this first.** That
> release changed a default so that the BLE scan `window` equals `interval` when WiFi is configured,
> where `window` previously defaulted to 30ms. Scanning is therefore continuous now - the same thing
> as the aggressive `1100ms/1100ms` warned about below, but on by default. WiFi and BLE share one
> radio, so a radio that never stops scanning has no time left to service an active connection: the
> link dies with a supervision timeout a few seconds after connecting, and devices sending large
> messages also lose the continuation notifications of split frames, which appears as
> `Failed to decode ...` or `incorrect CRC16`. Set the window back explicitly:
>
> ```yaml
> esp32_ble_tracker:
>   scan_parameters:
>     interval: 320ms
>     window: 30ms
> ```

* This is a well-known issue with instability of the BLE protocol - unfortunately I found not much
ways to make it more stable, but to put the BLE adapter as close as possible to the device. If
you see those errors - make sure nothing significant is crossing the line of sight from adapter
to the target device. If you feel like debugging, you can check those suggestions: https://community.home-assistant.io/t/ecoflow-ble-unofficial/774794/58

* Also that could be an unstable drivers for your BLE adapter or improper config of BLEProxy:
unfortunately linux kernel sometimes breaks the Bluetooth stack (it's very complicated), so one
solution I found is to use ESPHome BLE Proxy ([here you can find config I used](https://community.home-assistant.io/t/ecoflow-ble-unofficial/774794/42)). It's very important to make sure `scan_parameters` will not interrupt the
connectivity, in my case removing of those interval and window keys (marked minus and red in the diff) helped:
   ```diff
   ...
    esp32_ble_tracker:
      scan_parameters:
   -    interval: 1100ms
   -    window: 1100ms
        active: true
   ...
   ```
   That's my whole config right here in case someone just want to start from scratch (it uses 1 esp32 devboard per connection, because previously I had issues with disconnecting of my secondary SHP2 - now with separated devboards it works stable):
   ```yaml
   esphome:
     name: bluetooth-proxy-01
     friendly_name: Bluetooth Proxy 01

   esp32:
     board: esp32dev
     framework:
       type: esp-idf

   # Enable logging
   logger:

   # Enable Home Assistant API
   api:
     encryption:
       key: "<KEY_BASE64>"

   ota:
     - platform: esphome
       password: "<PASSWORD_OTA>"

   wifi:
     domain: .local
     ssid: !secret wifi_ssid
     password: !secret wifi_password

     # Enable fallback hotspot (captive portal) in case wifi connection fails
     ap:
       ssid: "Bluetooth-Proxy-01"
       password: "<PASSWORD_AP>"

   esp32_ble_tracker:
     scan_parameters:
       active: true

   bluetooth_proxy:
     active: true
     connection_slots: 1 # 1 connection per proxy - it's much more stable this way. Concurrent connections has tendency to fail.
   ```

* Another thing could haunt you - is the limited amount of slots on BLEProxy. So please make sure you
have not too much devices, otherwise they will fight for the slots and we don't need any hussle in
our automation.

* If you have SHP2 or another high-data device - it's recommended to switch to Ethernet-enabled BLEProxy,
for example `Waveshare ESP32-S3 ETH Development Board` - it allows to offload WiFi management to ETH and
shows much more stable behavior with such hungry clients like SHP2. Config:
   ```yaml
   esphome:
     name: bluetooth-proxy-04
     friendly_name: Bluetooth Proxy 04

   esp32:
     board: esp32-s3-devkitc-1
     flash_size: 16MB
     framework:
       type: esp-idf

   # Enable logging
   logger:

   # Enable Home Assistant API
   api:
     encryption:
       key: "<KEY_BASE64>"

   ota:
     - platform: esphome
       password: "<PASSWORD_OTA>"

   ethernet:
     type: W5500
     mosi_pin: GPIO11
     miso_pin: GPIO12
     clk_pin: GPIO13
     cs_pin: GPIO14
     reset_pin: GPIO9
     interrupt_pin: GPIO10
     #clock_speed: 25MHz

   esp32_ble_tracker:
     # The default scan parameters are recommended.
     # Aggressive scan settings (e.g., interval/window of 1100ms) typically
     # provide no benefit while increasing CPU usage and may cause
     # overheating on some PoE-based proxies.

   bluetooth_proxy:
     active: true
     connection_slots: 4

   button:
     - platform: restart
       name: "Reboot"
   ```

### **I want to see my device in Energy dashboard, but ef-ble is not visible there**

The thing is - Ecoflow devices are (with some exceptions) not providing any over time calculations,
they provide just momentary measurements. In order to calculate the actual W/h you need to take
those measurements and take an integral of them over time (find an area). We don't want to
complicate the integration even further (maintenance/support is already a serious burden) - so no
we're not going to do that.

Instead it's relatively simple to do using HA helpers, but that will require some work on your
side. Here are some useful links for you to figure it out:
* https://www.home-assistant.io/docs/energy/faq/#creating-an-energy-sensor-out-of-a-power-sensor
* https://www.home-assistant.io/integrations/integration/
* https://github.com/rabits/ha-ef-ble/discussions/444

And here is my simple setup as an example:
* I have 4xDPU inverters (HV and LV PV inputs) connected to 2xSHP2 panels (primary and secondary).
* I've connected 2xSHP2 panels to HA and receiving all the data needed through them.
* The idea:
   * Find all solar inputs, grid inputs, battery inputs and battery outputs
   * Convert their momentary measurements (W) to amount of energy per duration (W/h)
   * Put that into the Energy dashboard so it's easy to understand

1. Find all your important inputs and create Settings->Devices->Helper : Integral sensor:

    <img width="400" alt="primary_ch1_pv_hv" src="https://github.com/user-attachments/assets/03c11bd9-5eab-4125-9ad9-045b3a7bde90" /><img width="400" alt="primary_ch1_pv_lv" src="https://github.com/user-attachments/assets/4c15207b-22d0-476a-8bfe-1f6a18a378cf" />

2. Optional: Create templates to sum the needed inputs (just for convenience):

    <img width="400" alt="primary_ch1_input" src="https://github.com/user-attachments/assets/de031f49-a8c2-4de0-bd16-80833388c5e5" />

3. Use those created entities in your HA Energy dashboard:

    <img width="1000" alt="energy_dashboard" src="https://github.com/user-attachments/assets/e75f8b42-12ca-4d32-ba4c-58a65bae4d12" />
    <img width="400" alt="energy_config_1" src="https://github.com/user-attachments/assets/50dc056d-42b7-42a3-b150-4dd78d3011c2" /><img width="400" alt="energy_config_2" src="https://github.com/user-attachments/assets/1d796b2c-9802-4fda-9b02-b7e69232072f" />

Hopefully this helps!

### **My device is not supported, could you add it to the integration?**

I would gladly accept the change (PR) with the implementation - the framework in ef-ble allows to
relatively easy add a new device if it's based on BLEv2 EcoFlow protocol. But I would not be able
to create this logic for you, because:
1. I have no such device, means I can't properly test it and getting back and forth with the users
trying to figure out what's going wrong is a huge pain. So nope, no way I will spend my time on it.
2. I can make sure the integration works with my devices, because I have them. So long-term support
is possible just if you using the device through the integration. Devices getting new firmware, HA
updates frequently, so I have enough to think about already.
3. I'm lazy ass and would prefer someone else who needs the result to do the job. That how it goes.

But since EcoFlow is creating good hardware - I think we're in luck to have alot of people around,
so please create a ticket and it will wait for the developer with the device to add it's support.