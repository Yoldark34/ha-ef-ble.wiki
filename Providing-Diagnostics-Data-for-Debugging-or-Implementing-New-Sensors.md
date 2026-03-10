This page explains how to acquire data that can be used to implement new sensors or debug existing sensors and controls.

There are two ways to get this data:
1. Enable logging option `Log decrypted payloads`, go to logs, filter by `ef_ble` and copy all outputs
2. Enable packet collection for diagnostics and download diagnostics data

The latter is easier and preferred way to get this data. The following section explains how to get good samples.

> [!CAUTION]
> **NOTE: This is no longer the case in [v0.6.9](https://github.com/rabits/ha-ef-ble/releases/tag/v0.6.9) and higher - potentially sensitive data is encrypted and only accessible by developers of this integration.**
>
> Any of these options may expose sensitive data such as serial number, time zone or in the worst case your full GPS location and we're not able to redact it easily so be careful when sharing this data publicly. Most of the devices do not contain any sensitive info so it should be safe to share publicly - if you can find any sensitive info in the Ecoflow app or inputted it there at some point, it is likely that it will be sent in the messages. If you don't want to risk sharing these publicly, you can send it as an email to requests@gnox.dev as an attachment or a single use link to a file using a service such as https://wormhole.app/.

## Getting Diagnostics Data

<table>
  <tr align="center">
    <td><strong>Step 1</strong></td>
    <td><strong>Step 2</strong></td>
  </tr>
  <tr>
    <td>
      Open Integration page and open options of the device you want to get the data for
      <br><br>
      <a href="https://github.com/user-attachments/assets/eed7826f-fefa-4111-894c-e020b8b6a343" width="100%">
        <img width="100%" src="https://github.com/user-attachments/assets/eed7826f-fefa-4111-894c-e020b8b6a343" />
      </a>
    </td>
    <td>
      Check `Enable packet collection for diagnostics` option and click Submit button
      <br><br>
      <a href="https://github.com/user-attachments/assets/4c1017a0-c44a-453d-9f8e-9ffe9bca3b05" width="100%">
        <img width="100%" src="https://github.com/user-attachments/assets/4c1017a0-c44a-453d-9f8e-9ffe9bca3b05" />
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
      The data starts being collected right after you click submit and it's size is being stored in a bounded queue - if it goes above the limit (by default 100), it starts overwriting earliest data. This means that you can download diagnostics data multiple times - each file will contain the last 100 packets. <br><br>
      <b>If you're collecting samples for controls, try to change it from the app at least once before downloading diagnostics data.</b>
      <br><br>
      <b>If you're collecting data for sensors, try to write down the approximate values from the app before downloading and providing them along with the diagnostics file.</b>
    </td>
    <td>
      Download diagnostics data from the device page and disable packet collection from options. Upload this file along with approximate values from the last step to an issue.
      <br><br>  
      <a href="https://github.com/user-attachments/assets/3ecb9aae-0ea1-466e-8841-25fdbfdb60a6" width="100%">
        <img width="100%" src="https://github.com/user-attachments/assets/3ecb9aae-0ea1-466e-8841-25fdbfdb60a6" />
      </a>
    </td>
  </tr>
</table>

