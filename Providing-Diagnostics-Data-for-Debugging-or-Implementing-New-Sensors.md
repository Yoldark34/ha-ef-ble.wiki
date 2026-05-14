This page explains how to acquire data that can be used to implement new sensors, debug existing sensors and controls, or troubleshoot connection problems.

There are two ways to get this data:
1. Enable logging option `Log decrypted payloads`, go to logs, filter by `ef_ble` and copy all outputs
2. Enable packet collection in the integration's diagnostics options and download diagnostics data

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
      Expand the <code>Diagnostics</code> section, check <code>Enable packet collection</code> and click Submit button. The diagnostics options are now grouped in their own collapsible section together with the encryption and on-error options.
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

## Diagnostics Options Reference

All diagnostics-related toggles live in the `Diagnostics` collapsible section of the device options:

- **Save diagnostics on exception** _([v0.9.1](https://github.com/rabits/ha-ef-ble/releases/tag/v0.9.1)+)_ - when enabled, packets are collected from the start of every connection attempt and, on any connection error, a full diagnostics snapshot (packets, errors, session keys, connection state history, the triggering exception and its traceback) is automatically written to disk. Useful for capturing transient failures that you cannot reproduce on demand.
- **Enable packet collection** - turns on the bounded packet buffer used by the regular "Download diagnostics" flow described above. Required if you want a meaningful diagnostics file. Some devices may contain identifying information in their messages, so keep encryption enabled when you plan to share the file.
- **Number of packets to store** - size of the bounded buffer; older packets are discarded once the limit is reached. Defaults to 100, which is enough for most cases.
- **Encrypt diagnostics data** - when enabled (default), sensitive parts of the diagnostics file (packets, session keys, manufacturer data, exception messages) are encrypted with a key only the integration developers have. Disable only if you need raw data for local debugging.

## What to Do If You Encounter an Error

> [!NOTE]
> Automatic diagnostics on connection error are only available from version **[0.9.1](https://github.com/rabits/ha-ef-ble/releases/tag/v0.9.1)** onwards. On older versions, follow the regular "Getting Diagnostics Data" steps above instead.

If your device fails to connect, fails to authenticate, or repeatedly disconnects, the easiest way to provide actionable data is to use the **Save diagnostics on exception** option:

1. Open the integration page, open the options for the affected device, expand the `Diagnostics` section.
2. Enable `Save diagnostics on exception` and click Submit. This automatically enables packet collection, so you don't need to toggle it separately.
3. Reload the integration (or wait for the next failed connection attempt).
4. Once the error has happened, the integration writes a snapshot file to the integration's `.diagnostics` folder inside your Home Assistant configuration directory:

   ```
   <config>/custom_components/ef_ble/.diagnostics/<sn_prefix>_exception_<timestamp>.json
   ```

   The exact path is also logged at INFO level as `Diagnostics saved to …` so you can find it in the Home Assistant log. The error message shown in the UI (for example "Could not connect to the device") will also mention that a diagnostics file has been saved when this option is enabled.
5. Attach the resulting `*_exception_*.json` file to your GitHub issue. The relevant fields are encrypted with the developer key by default, so it is safe to share publicly; if you disabled encryption, share via email (requests@gnox.dev) or a one-time file service such as https://wormhole.app/ instead.

> [!TIP]
> Snapshot files accumulate in the `.diagnostics` folder until you remove them. If you've already attached the file to an issue, feel free to delete the older snapshots to keep the folder clean.

If the failure happens while initially adding the device (so you have no options page yet), use the regular `Download diagnostics` button on the device page after the device has been added at least once - that path also includes the buffered packets and connection state history.
