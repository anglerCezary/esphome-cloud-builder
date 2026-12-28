# ESPHome Cloud Builder

[🇵🇱 Polski](README.md) | 🇬🇧 English

**Compile ESPHome firmware in the cloud, from your browser, without installing anything on your computer.**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/anglerCezary/esphome-cloud-builder)

This repository runs **ESPHome Device Builder** (formerly the ESPHome Dashboard) in GitHub Codespaces. You get a temporary cloud computer with ESPHome ready to use, compile your configuration and download the `.bin` file.

- The ESPHome version is pinned (currently **2026.12.2**), so builds are repeatable.
- You can switch to any other version by editing one line.
- You can ask an AI agent for help right in the editor.

## 💡 Who is it for?

**It helps if you:**
- have a slow machine (Chromebook, tablet, old laptop),
- are learning ESPHome and don't want to install anything,
- want to check a YAML configuration or try a different ESPHome version,
- work in a team where everyone should use the same version.

**It does not replace:**
- flashing over USB or OTA, which you do from your own computer ([how?](#5-flash-your-device)),
- the Home Assistant integration.

**All you need** is a browser, an internet connection and a free GitHub account. You don't need Home Assistant, Python or Docker.

## 📖 How to use it

### 1. Start the environment

Click **Open in GitHub Codespaces** at the top of this page and confirm. You can also use **Code → Codespaces → Create codespace on main**:

<img width="900" alt="Creating a codespace from the repository page" src="https://github.com/user-attachments/assets/697140ab-390e-4d05-9f63-8b75f5727ec1" />

### 2. Wait for the dashboard

After a few minutes, ESPHome Device Builder should open in a new tab. If it doesn't, allow pop-ups in your browser, or open the **Ports** tab in the editor, hover over the **ESPHome Device Builder (6052)** row and click the globe icon.

<img width="900" alt="The Codespaces editor with the Ports tab and AI agent chat (Polish interface)" src="docs/codespace.png" />

This is the dashboard on first start:

<img width="900" alt="ESPHome Device Builder on first start (Polish interface)" src="docs/dashboard.png" />

The interface follows your language. The screenshots here show the Polish version.

### 3. Add a configuration

Pick one:

- **New device:** click **Create device** and follow the wizard.
- **You already have a YAML file:** drag it into the `esphome/` folder in the editor.
- **By hand:** create a file, for example `esphome/my-esp32.yaml`:

```yaml
esphome:
  name: my-esp32

esp32:
  variant: esp32

# Logging
logger:

# Home Assistant API
api:
  encryption:
    key: !secret api_key

# OTA encrypted with the same key as the API
ota:
  - platform: esphome
    encryption:

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

and `esphome/secrets.yaml` with your passwords:

```yaml
wifi_ssid: "MyWiFi"
wifi_password: "mypassword"
api_key: "PASTE_KEY"   # generate in the terminal: openssl rand -base64 32
```

> 🔒 `secrets.yaml` is listed in `.gitignore`, so it won't end up in the repository. Other YAML files are not ignored. Don't put passwords or keys in them if you plan to save them to a public repository.

### 4. Compile and download the firmware

1. Open your device in the dashboard and click **Install**.
2. Expand **Advanced options** and choose **Download firmware binary**.

   <img width="500" alt="Advanced options, then Download firmware binary (Polish interface)" src="docs/install.png" />

3. Wait for the build to finish. The first one takes longer because the ESP-IDF tools are downloaded.
4. Choose **Factory image** and save the `.bin` file.

   <img width="700" alt="Choosing which file to download after the build (Polish interface)" src="docs/download.png" />

The **OTA** option is for devices that already run ESPHome.

### 5. Flash your device

The codespace runs in the cloud, so it **cannot reach** your USB ports or home network. Flash the downloaded file from your own computer using one of these:

**ESPHome Web** (in the browser, nothing to install)
1. Open https://web.esphome.io in Chrome or Edge.
2. Connect the ESP over USB, click **Connect** and select the port.
3. Click **Install**, select the downloaded `.bin` file and confirm.

**ESP_Flasher** (app for Windows, macOS and Linux)
1. Download it from https://github.com/Jason2866/ESP_Flasher/releases
2. Select the port and the `.bin` file, then click **Flash ESP**.

**esptool** (advanced, example for ESP32)
```bash
pip install esptool
esptool --port /dev/ttyUSB0 write-flash 0x0 firmware.factory.bin
```

### 6. Clean up

Save any YAML and `.bin` files you want to keep to your computer, then delete the codespace at https://github.com/codespaces (**⋯ → Delete**).

A stopped codespace still uses your free storage quota. By default, GitHub deletes it after 30 days of inactivity, along with its files. A free account includes 120 core hours per month (60 hours on a 2-core machine) and 15 GB-months of storage ([current limits](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)).

## 📌 Changing the ESPHome version

This project deliberately avoids the `latest` and `stable` images. The version is set by this line in `docker-compose.yml`:

```yaml
image: ghcr.io/esphome/esphome:2026.12.2
```

1. Check the available versions: https://github.com/esphome/esphome/releases
2. Change the number in `docker-compose.yml`.
3. Run in the terminal:
   ```bash
   docker compose up -d
   ```

> ⚠️ Versions older than 2026.6 have the old dashboard, so the buttons have different names. Among newer ones, use 2026.11.3 or later, which fixes a critical security flaw in Device Builder.

Don't want to edit the file? Tell the AI agent what to change:

<img width="900" alt="Asking the AI agent to change the version" src="https://github.com/user-attachments/assets/f45b01fe-eeb9-4508-a791-08b1f14fcfbd" />
<img width="900" alt="The change made by the AI agent" src="https://github.com/user-attachments/assets/69e2156a-1331-41c6-93a3-38ca3adeeffe" />

## 🛠️ Troubleshooting

**The dashboard doesn't open.** Check in the terminal that the container is running: `docker compose ps`. If it isn't listed, run `docker compose up -d`.

**The dashboard loads but doesn't connect (403 / WebSocket error).** Device Builder checks the domain you connect from. For Codespaces, `docker-compose.yml` sets it in `ESPHOME_TRUSTED_DOMAINS`. On another platform, add its domain there.

**An old configuration doesn't compile.** ESPHome syntax changes between versions. Check the [changelog](https://esphome.io/changelog/) or switch to the version the configuration worked with.

**What happened to Gitpod/Ona?** Ona Cloud (formerly Gitpod) was shut down on 31 October 2026, so this project now runs in GitHub Codespaces.

## 📚 Links

- [ESPHome documentation](https://esphome.io)
- [Home Assistant forum, ESPHome section](https://community.home-assistant.io/c/esphome)
- [Polish forum arturhome.pl](https://forum.arturhome.pl/)
- [ESP_Flasher](https://github.com/Jason2866/ESP_Flasher)

## 🙏 Thanks

- [@benzino77](https://github.com/benzino77) for the inspiration of [tasmocompiler](https://github.com/benzino77/tasmocompiler), which introduced me to cloud development platforms
- [The ESPHome team](https://esphome.io) for a fantastic tool
- [Jason2866](https://github.com/Jason2866) for ESP_Flasher
- The ESPHome and Home Assistant communities for their constant help

## License

[MIT](https://opensource.org/licenses/MIT): you may use, copy and modify it, including commercially, as long as you keep the author notice. No warranty, use at your own risk.
