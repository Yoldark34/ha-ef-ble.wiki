# Requesting Support for New Devices

If you own a device that is not yet supported, you can send us a request to add it, but we do need some data from the device. This page will explain how to obtain this data.

> [!IMPORTANT]
> All devices that can connect to the app over bluetooth are theoretically possible to add to this integration, but some of them may need more work than others. **This integration does not support all of the available protocols**, but it **should work with most of the 3rd generation and some 2nd generation devices**. 
>
> It is possible to add support for more protocols, but it would take too much effort trying to reverse engineer it without owning these devices - main developers of this integration only own a few of the 3rd generation devices.

# Connecting to Unsupported Devices

Starting from version [v0.6.0](https://github.com/rabits/ha-ef-ble/releases/tag/v0.6.0), this integration allows connection to devices that are not yet supported for the purpose of collecting raw packets that we can use for adding support for new devices.

The following sections are steps to get the diagnostics info.

## 1. Add an Unsupported Device through this Integration

<table>
  <tr align="center">
    <td><strong>Step 1</strong></td>
    <td><strong>Step 2</strong></td>
  </tr>
  <tr>
    <td>
      Add Integration<br><br>
      <a href="https://github.com/user-attachments/assets/3cf59b0b-8aa5-49c6-874f-d0dad46829a8">
        <img width="100%" src="https://github.com/user-attachments/assets/3cf59b0b-8aa5-49c6-874f-d0dad46829a8" />
      </a>
    </td>
    <td>
      Select <b>Ecoflow BLE</b><br><br>
      <a href="https://github.com/user-attachments/assets/4cd734ee-4f60-4051-a18b-9cd8e4b0ab73">
        <img width="100%" src="https://github.com/user-attachments/assets/4cd734ee-4f60-4051-a18b-9cd8e4b0ab73" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr align="center">
    <td><strong>Step 3</strong></td>
    <td><strong>Step 4</strong></td>
  </tr>
  <tr>
    <td>
      Click <b>Next</b>.<br>
      If you have discovered device that you didn't or don't want to add, see the next table otherwise.<br><br>
      <a href="https://github.com/user-attachments/assets/7307a1d7-f9e0-4822-814a-5fd70991c4ee">
        <img alt="3_a" src="https://github.com/user-attachments/assets/7307a1d7-f9e0-4822-814a-5fd70991c4ee" />
      </a>
    </td>
    <td>
      Fill in your user id or fill it with the login form and click <b>Submit</b>. Wait until the device connects - there are few different errors you can get, see error section to see how to resolve them.<br><br>
      <a href="https://github.com/user-attachments/assets/9d38ae14-e7e3-4e2f-bc5f-4b1fb8d126b1">
        <img alt="4_a" src="https://github.com/user-attachments/assets/9d38ae14-e7e3-4e2f-bc5f-4b1fb8d126b1" />
      </a>
    </td>
  </tr>
</table>

### Alternate Steps with Discovered Devices

If you have some discovered devices, the form will have one more step that adds discovered devices.
<table>
  <tr align="center">
    <td><strong>Step 3 A</strong></td>
    <td><strong>Step 3 B</strong></td>
  </tr>
  <tr>
    <td>
      Select <b>Set up another instance of Ecoflow BLE</b><br><br>
      <a href="https://github.com/user-attachments/assets/76f8985a-4d2b-449d-984e-cf8f08fe3d9d">
        <img width="100%" src="https://github.com/user-attachments/assets/76f8985a-4d2b-449d-984e-cf8f08fe3d9d" />
      </a>
    <td>
      Select the [Unsupported] device and continue from step 4<br><br>
      <a href="https://github.com/user-attachments/assets/5dabff57-f661-4f35-8865-b4de281b5957">     
        <img width="100%" src="https://github.com/user-attachments/assets/5dabff57-f661-4f35-8865-b4de281b5957" />
      </a>
    </td>
  </tr>
</table>

### Common errors

There are few types of common errors that can occur during connection:
1. **Device disconnected before it could authenticate** - if switching to different packet version does not help, this device uses currently unsupported packet version or different authentication procedure - in this case it has to be reverse engineered.
1. **Could not connect to the device - connection timed out** - device may have turned off, connected to another device or there is a lot of interference - try increasing connection timeout and bring the device closer to the bluetooth adapter
1. **Device authentication failed** - your user ID is most likely incorrect, you may have logged in to a server in a different region - try changing the region. If this does not help, the authentication procedure may have changed and it has to be reverse engineered.

## 2. Collect Diagnostics Info

If you successfully added the device, go to the device page and wait until the sensor **Collecting diagnostics data** changes to **done**. Packets are stored in a bounded queue so packets are collected even after this sensor changes to **done**, just the old ones are being overriden. This means that diagnostics data changes in time and this can help with identification of fields. Try to have the device under load and mark what ports are being active when you download the data.

> [!CAUTION]
> Some devices may send identifying information about you in the messages such as time zone, serial numbers or in the worst case your full GPS information (i.e. SHP). If you don't want to risk sharing these publicly, you can send it as an email to `requests@gnox.dev` as an attachment or a single use link to a file using a service such as https://wormhole.app.
>
> **NOTE: Starting from [v0.6.9](https://github.com/rabits/ha-ef-ble/releases/tag/v0.6.9), potentially sensitive data is encrypted and only accessible by developers of this integration.**

<table>
  <tr align="center">
    <td><strong>Step 5</strong></td>
    <td><strong>Step 6</strong></td>
  </tr>
  <tr>
    <td>
      Wait until collection sensor changes to <b>done</b> and try to have the device under load on different ports during this timeframe<br><br>
      <a href="https://github.com/user-attachments/assets/64cc97b9-387d-41d7-8e3a-0bcb5c5453e0" width="100%">
        <img width="100%" src="https://github.com/user-attachments/assets/64cc97b9-387d-41d7-8e3a-0bcb5c5453e0" />
      </a>
    </td>
    <td>
      Data is still being collected after sensors changes to <b>done</b> - what matters is the time of downloading. This means that you can for example put different port under load for few seconds and download the data even after collection is <b>done</b> and upload multiple files. Make sure to mark what ports are under load and approximate values - this will really speed up development.<br><br>
      <a href="https://github.com/user-attachments/assets/9db4aace-b29e-46de-a48d-614f5fff2aba" width="100%">
        <img width="100%" src="https://github.com/user-attachments/assets/9db4aace-b29e-46de-a48d-614f5fff2aba" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr align="center">
    <td><strong>Step 7</strong></td>
  </tr>
  <tr>
    <td>
     You can now use button <b>Download diagnostics</b> and create a github issue and upload json(s) there.<br><br>
      <a href="https://github.com/user-attachments/assets/cf9791bc-d1b7-43e7-ac6b-5578c14ac59f">
        <img width="100%" src="https://github.com/user-attachments/assets/cf9791bc-d1b7-43e7-ac6b-5578c14ac59f" />
      </a>
    </td>
  </tr>
</table>



    
