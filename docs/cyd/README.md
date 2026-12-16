# HellzGate C5 · CYD touchscreen setup

[Download the CYD User Guide (PDF, 6 pages)](https://github.com/Hellz0wnzJ00/hellzgate/raw/refs/heads/main/docs/cyd/HellzGate-CYD-User-Guide.pdf)

Use a Cheap Yellow Display (CYD) as a touchscreen for your wired FullGate. The CYD connects directly to M1’s Wi-Fi hotspot, so you can use the panel without internet access. The master board (M1) runs the survey and saves the CSV to its own microSD card.

> **Bench build · HellzGate CYD Control Panel 0.2**  
> The panel has compiled and passed host-side checks. Touch, display, reconnect and live commands still need an on-device test. This guide follows the M1 interface in HellzGate firmware v0.8.4 Beta for the I²C cluster. Pairing with v0.8.4.1 is unverified.

**Already have Control Panel 0.2 on the display?** Start with [Connect to your Gate](#connect-to-your-gate).  
**New display or different firmware?** Start with [Prepare the display](#prepare-the-display).

## Prepare the display

Check the label and controller before choosing an image. This build targets the **ESP32-2432S028R two-USB variant**, with a classic ESP32, 4 MB flash, a 320 × 240 ILI9341_2-compatible LCD and XPT2046 resistive touch. Similar-looking boards can use different controllers. [CYD hardware reference](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display/blob/main/PINS.md)

If you have the matching **0.2 bench package**, expand **Install on Windows** below. If you need the package, check with the HellzGate team before flashing. The Gate and its scanners use separate firmware. [HellzGate support](https://hellzgate.com/contact.html)

<details>
<summary><strong>Install on Windows</strong></summary>

Writing the merged image replaces the software and settings on the display.

1. Connect only the CYD to the PC with a USB **data** cable. Find its port in Device Manager. Replace `COMx` below with that port.
2. Open PowerShell in the extracted package folder. Compare this hash with the image entry in `SHA256SUMS.txt`:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\HellzGate-CYD-Control-Panel-0.2-merged-0x0.bin
   ```

3. With esptool 4.5.1 installed, identify the chip. Confirm it reports a classic ESP32 and 4 MB flash. Back up the display using a fresh filename:

   ```powershell
   py -m esptool --chip esp32 --port COMx flash_id
   py -m esptool --chip esp32 --port COMx read_flash 0x000000 0x400000 cyd-before-panel.bin
   ```

4. Once the hash matches and the backup succeeds, write the merged image. Wait for successful verification, then restart the CYD.

   ```powershell
   py -m esptool --chip esp32 --port COMx write_flash 0x0000 .\HellzGate-CYD-Control-Panel-0.2-merged-0x0.bin
   ```

</details>

## Connect to your Gate

1. **Start M1.** On your phone, join Wi-Fi **`hellzgate`** with the stock password **`hellzgate`**. Stay connected if the phone warns that there’s no internet.
2. **Check the dashboard.** Open **`http://192.168.4.1/`** on the phone. If the hotspot is off, use M1’s physical **BOOT** hotspot toggle after M1 has finished starting. [Gate firmware and hotspot help](https://hellzgate.com/firmware.html)
3. **Power the CYD by USB.** On first boot, tap and release the center of each calibration cross with a stylus. The fourth tap checks alignment. The CYD joins the stock hotspot automatically.
4. **Look for `M1 ONLINE`.** Open **Nodes** on the CYD. Compare one reporting scanner’s link, ID and state with the phone dashboard. If they match, you’re seeing data from your Gate.

## Record your first survey

| Step | On the touchscreen |
| --- | --- |
| 1 · Choose a mode | Under **Survey**, select **Wi-Fi only** or **Wi-Fi + BLE** and confirm. The applied count shows how many online wired scanners accepted the mode. |
| 2 · Check storage | Open **Board → Storage/GPS**. Confirm M1’s card is mounted and has free space. Wait for a GPS fix if you need location in the log. |
| 3 · Start | Open **Run**, optionally choose **Name…**, then **Start run → Confirm**. Look for **Recording** and check the recording destination. |
| 4 · Monitor | **Run** shows time and records. **Survey** shows session totals. **Nodes** shows which scanners are reporting. Tap **Cinder**, the panel’s radio hound, for a status message. |
| 5 · Stop and save | Tap **Stop run → Confirm**. Keep M1 powered until it shows **Stopped**. Check saved rows in **Board → Storage/GPS**. The closed CSV is on **M1’s card**. |

## If something looks wrong

| On screen | What to do |
| --- | --- |
| **M1 OFFLINE** | Check the phone can still open the dashboard. The stock CYD build expects the default hotspot credentials. Changed credentials require a matching panel build. |
| **Unsupported M1 status** | Check the master firmware version and the panel version. The CYD needs the wired M1 status interface. |
| **Waiting for M1…** | Let status refresh and check what M1 actually did before repeating a command. |
| **No nodes reported** | Compare with the phone dashboard. A scanner appears after its first report. |
| Taps miss their targets | Open **Board → Hardware → Calibrate touch** and repeat the four taps. |
| No active card file | Check the run is recording, then check card mount, free space and write errors under **Board → Storage/GPS**. |
