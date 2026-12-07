# Dot Middleware for macOS

<p align="center">
  <img src="images/app-icon.png" width="96" alt="Dot Middleware app icon">
</p>

Dot Middleware for macOS is a connector app that runs in the background on your Mac and prints tactile graphics sent from web pages and apps to a DotPad connected via Bluetooth. You need it to print to DotPad from services such as Dot Canvas Web.

<p align="center">
  <a href="https://github.com/dotincorp/dotpad-application/raw/main/dot-middleware/macos/download/dot-middleware-0.0.1-beta.dmg">
    <img src="https://img.shields.io/badge/Download_for_macOS-v0.0.1--beta_·_23_MB-000000?style=for-the-badge&logo=apple&logoColor=white"
         alt="Download Dot Middleware for macOS (v0.0.1-beta, DMG, 23 MB)">
  </a>
</p>

<p align="center">
  v0.0.1-beta · DMG 23 MB · macOS 10.14+ · Apple Silicon / Intel
</p>

> [!NOTE]
> After installation, the app appears as **DotPadConnect** in your Applications folder. The app window is titled "Dot Middleware".

## Key Features

- **Find and add DotPads** — scan for nearby DotPads over Bluetooth, with signal strength (RSSI) shown for each device.
- **Manage multiple devices** — connect, disconnect, or remove all added DotPads at once.
- **Local print API** — web pages and apps send 300-cell tactile graphics to `http://127.0.0.1:8291/send`, and the app prints them on DotPad.

## How to Use

### 1. Launch the app

Open **DotPadConnect** from the Applications folder. Keep it running while you print to DotPad.

### 2. Add Dot Pad

<img src="images/middleware.png" width="720" alt="The Dot Middleware tab of the DotApps window, showing the Manage Devices page with an empty device list and the Disconnect all, Connect all, and Register Device buttons.">

Turn on your DotPad, click **Add Dot Pad**, and click **Add** next to your device. Devices are listed with their signal strength (RSSI); a value closer to 0 means a stronger signal.

### 3. Connect

Click **Connect all** to connect the added DotPads. Use **Disconnect all** to disconnect them and **Delete all** to remove them from the list.

### 4. Print

Print from a service such as Dot Canvas Web. The tactile graphic appears on the connected DotPad.

<img src="images/dotpad.jpg" width="600" alt="A DotPad displaying a tactile graphic printed through Dot Middleware.">

## Installation

1. Open `dot-middleware-0.0.1-beta.dmg`.
2. Drag **DotPadConnect** into the **Applications** folder.

   <img src="images/install-step1.png" width="720" alt="The DMG window with an arrow from DotPadConnect to the Applications folder, and the Applications folder in Finder with DotPadConnect selected.">

3. Launch **DotPadConnect**. If macOS says the app cannot be opened because Apple cannot check it for malicious software, this is expected for the current build. Go to **System Settings › Privacy & Security** and click **Open Anyway**.

   <img src="images/install-step2.png" width="720" alt="The macOS warning that DotPadConnect cannot be opened, and System Settings › Privacy & Security with the Open Anyway button highlighted.">

4. When asked, allow **Bluetooth** access so the app can find and connect to DotPad.

## API Usage

<details>
<summary>Dot Pad print API</summary>

**Endpoint**

```
POST http://127.0.0.1:8291/send
Content-Type: application/json
```

**Request body**

```json
{
  "SENDER": "CANVAS",
  "TYPE": "PRINT_DOTPAD",
  "MESSAGE": "Tactile hex data to be printed on 300 cells"
}
```

**Example (curl)**

```sh
curl -X POST http://127.0.0.1:8291/send \
  -H "Content-Type: application/json" \
  -d '{"SENDER":"CANVAS","TYPE":"PRINT_DOTPAD","MESSAGE":"<300-cell hex data>"}'
```

**Check the result** — with the app running and a DotPad connected, send the request (for example, from Postman). The graphic appears on DotPad.

<img src="images/postman.gif" width="701" alt="Postman sending a POST request to http://127.0.0.1:8291/send with a raw JSON body containing SENDER CANVAS, TYPE PRINT_DOTPAD, and the hex MESSAGE data.">

</details>

## System Requirements

| Item | Requirement |
|------|-------------|
| OS | macOS 10.14 (Mojave) or later |
| CPU | Apple Silicon or Intel (Universal) |
| Connection | Bluetooth |
| Device | DotPad |
| Network | Local port 8291 must be available |

## Release Notes

See [releases.json](releases.json).
