# 🐦 Vogel-Kamera-Linux

> 🌐 **Projektseite mit Bildern und Videos:** [kamera-linux.de/vogel-kamera-linux](https://kamera-linux.de/vogel-kamera-linux/)
>
> 🌐 **Other languages:** short summaries in [🇬🇧 English](docs/i18n/README.md) and [🇯🇵 日本語](docs/i18n/README.ja.md) – the full documentation is in German.

![Vogel-Kamera-Linux Modell 2026-01](assets/vogelhaus-kamera-solo-neu-3.png)

> [!TIP]
> ### 🖨️ Vogelhaus zum Selberdrucken – Druckdaten jetzt online!
> Die 3D-Druckdaten für das aktuelle Vogelhaus (Modell 2026-01, siehe Bild) gibt es auf MakerWorld:
> **[Bird Feeder with AI](https://makerworld.com/de/models/3958284-bird-feeder-with-ai#profileId-4612910)**
>
> [![Druckdaten auf MakerWorld](https://img.shields.io/badge/MakerWorld-Druckdaten_herunterladen-00AE42?style=for-the-badge&logo=bambulab&logoColor=white)](https://makerworld.com/de/models/3958284-bird-feeder-with-ai#profileId-4612910)

## Release v2.6.0 — Strom- & WLAN-Monitoring 🔌

- **Version:** v2.6.0 (16. November 2026)
- **🔌 Versorgungsspannung und Unterspannung im Dashboard** – zeigt sofort, wenn Kabel oder Powerbank nicht reichen
- **📶 WLAN-Signal und Eingriffe des Watchdogs** als Verlauf
- **🐦 Auswertung der Erkennungen:** Aktivität nach Uhrzeit, Confidence-Verteilung, Auslösungen pro Tag/Woche
- **🔋 Restlaufzeit realistischer** und in Stunden; dazu Neustarts, Lüfter, NPU-Takt, Leistung je Anschluss

**Update:** [`./ansible/build_and_deploy.sh --update`](ansible/build_and_deploy.sh)  
**Changelog:** [`CHANGELOG.md`](CHANGELOG.md)  
**Release Notes:** [`releases/v2.6.0/`](releases/v2.6.0/RELEASE_NOTES_v2.6.0.md)

[![Version](https://img.shields.io/badge/Version-v2.6.0-brightgreen)](https://github.com/kamera-linux/vogel-kamera-linux/releases/tag/v2.6.0)
[![Camera Controls](https://img.shields.io/badge/Camera-10%20Parameters-blue)]()
[![Slow-Motion](https://img.shields.io/badge/Slow--Motion-2304x1296%40%2056fps-ff9800)]()
[![Security](https://img.shields.io/badge/Auth-JWT%20%2B%20TOTP-critical)]()
[![CI](https://github.com/kamera-linux/vogel-kamera-linux/actions/workflows/ci.yml/badge.svg)](https://github.com/kamera-linux/vogel-kamera-linux/actions/workflows/ci.yml)
[![Docker Web API](https://img.shields.io/badge/Architecture-Docker%20Web%20API-success)]()

### v2.4.2 (Archiv)
**Erkennungsziele & Online-Hilfe**
- **Version:** v2.4.2 (7. November 2026)
- Erkennungsziel bleibt nach Neustart erhalten, Online-Hilfe und Wiki aktualisiert
- Siehe [Archiv-Release](releases/v2.4.2/RELEASE_NOTES_v2.4.2.md) für Details

### v2.4.1 (Archiv)
**Security-Audit**
- **Version:** v2.4.1 (7. November 2026)
- Alle Funde aus dem [Security-Audit](docs/SECURITY-AUDIT-2026-11.md) behoben, SSH nur mit Schlüssel
- Siehe [Archiv-Release](releases/v2.4.1/RELEASE_NOTES_v2.4.1.md) für Details

### v2.4.0 (Archiv)
**Powerbank-Überwachung**
- **Version:** v2.4.0 (7. November 2026)
- Anker Prime 27K/250W per Bluetooth im Webinterface, Warnung bei 10 %, Shutdown bei 5 %
- Siehe [Archiv-Release](releases/v2.4.0/RELEASE_NOTES_v2.4.0.md) für Details

### v2.3.9 (Archiv)
**Sicherheit, Code-Struktur & CI**
- **Version:** v2.3.9 (6. November 2026)
- Login-Token nicht mehr in URLs, Daemon als Paket `pi_daemon/`, CI mit ruff + pytest
- Siehe [Archiv-Release](releases/v2.3.9/RELEASE_NOTES_v2.3.9.md) für Details

### v2.3.8 (Archiv)
**Ansible Toolchain & E2E-Test Verbesserungen**
- **Version:** v2.3.8 (22. August 2026)
- Siehe [Archiv-Release](releases/v2.3.8/RELEASE_NOTES_v2.3.8.md) für Details oder CHANGELOG.md

### v2.3.5 (Archiv)
**Slow-Motion Upgrade · High-Performance Recording**
- **Version:** v2.3.5 (5. Mai 2026)
- Zeitlupe HQ 2304×1296 @ 56fps und 120fps-Modus, beide im Web-Dashboard wählbar
- Siehe [Archiv-Release](releases/v2.3.5/RELEASE_NOTES_v2.3.5.md) für Details

### v2.3.4 (Archiv)
**Audio Quality Upgrade · Professional Recording**
- **Version:** v2.3.4 (5. Mai 2026)
- Siehe [Archiv-Release](releases/v2.3.4/RELEASE_NOTES_v2.3.4.md) für Details oder CHANGELOG.md

### v2.2.5 (Archiv)
**EV & AWB Sliders**
- **Version:** v2.2.5 (21. März 2026)
- Siehe [Archiv-Release](releases/v2.2.5/) für Details oder CHANGELOG.md

### v2.2.4 (Archiv)
**Manueller Fokus-Slider**
- **Version:** v2.2.4 (20. März 2026)
- Siehe [Archiv-Release](releases/v2.2.4/) für Details oder CHANGELOG.md

### v2.2.3 (Archiv)
**Aufnahmedauer-Fix & Dashboard-Korrektionen**
- **Version:** v2.2.3 (März 2026)
- Siehe [Archiv-Release](releases/v2.2.3/) für Details oder CHANGELOG.md

> ⚠️ **Raspberry Pi OS Trixie (Debian 13):** Diese Version ist für **Trixie** optimiert.  
> 📘 **Für Bookworm (Debian 12):** Verwenden Sie den [bookworm-legacy-Branch (v1.2.x)](https://github.com/kamera-linux/vogel-kamera-linux/tree/bookworm-legacy)  
> 📖 **Migration-Guide:** [legacy/docs/TRIXIE-MIGRATION.md](legacy/docs/TRIXIE-MIGRATION.md)

![Komplettes Vogel-Kamera System](assets/WebGUI-neu-Start.png)

**🐦 Professionelles Vogel-Beobachtungssystem mit KI-gestützter Objekterkennung**

`vogel-kamera-linux` ist ein **Open-Source-Projekt** zur ferngesteuerten Überwachung von Vogelhäusern mittels Raspberry Pi 5 Kamera. Das System kombiniert hochauflösende Video-/Audio-Aufnahmen mit **YOLOv8-KI-Erkennung auf dem Hailo-8** für automatische Vogelerkennung und -aufzeichnung.

### 🚀 Quickstart
```bash
# 1. Konfiguration: persönliche Werte eintragen (.env wird nicht versioniert)
cp ansible/.env.example ansible/.env && nano ansible/.env

# 2. Erstinstallation auf dem Raspberry Pi
./ansible/build_and_deploy.sh --install

# 3. Web-GUI im Browser öffnen
# https://<PI_HOST>:8443/
```

> 📺 **Live-Demo:** [YouTube-Kanal](https://www.youtube.com/@vogel-kamera-linux) - Echte Aufnahmen vom vogel-kamera-linux System!

## 📖 Überblick

**vogel-kamera-linux** ist ein vollständiges Remote-Kamera-System für Naturbeobachtung, entwickelt für **Raspberry Pi 5** mit Python 3.13+. Das Projekt kombiniert moderne Kamera-Hardware (IMX708) mit KI-Objekterkennung (YOLOv8 auf dem Hailo-8) für automatische Vogelerkennung.

**🎯 Hauptanwendung:** Ferngesteuerte Vogelhaus-Überwachung mit automatischer Aufnahme bei Vogel-Erkennung, inklusive HD-Video (bis 4K), Zeitlupe (120fps) und synchroner Audio-Aufzeichnung über USB-Mikrofon.

### 📺 Live-Beispiele & YouTube-Kanal

[![YouTube Channel](https://img.shields.io/badge/📺_YouTube_Kanal-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@vogel-kamera-linux)

**Echte Aufnahmen vom vogel-kamera-linux System** - Live-Vogelerkennung, Zeitlupen-Aufnahmen, 4K-Videos!

<!-- YOUTUBE_VIDEOS_START -->
**📺 Aktuelle Videos:**

| 🎬 Video | 📅 Datum | ⏱️ Dauer | 👁️ Views | 👍 Likes | 💬 Komm. |
|----------|----------|----------|----------|----------|---------|
| [**Vogelhaus-Highlights 2026 – Stieglitz, Kernbeißer,...**](https://www.youtube.com/watch?v=b8jPdtfGhSY) | 13.11.2026 | 0:59 | 72 | 5 | 0 |
| [**Vogel-Kamera mit Raspberry Pi 5 und KI – Einrichtu...**](https://www.youtube.com/watch?v=HqzKHBYs-DA) | 12.11.2026 | 8:16 | 110 | 4 | 0 |
| [**🐦 Haussperlinge am Vogelhaus (Zeitlupe)**](https://www.youtube.com/watch?v=XdpjpbCXhQE) | 29.08.2026 | 1:56 | 151 | 5 | 1 |
| [**🐦 Sumpfmeise beim Hamstern (Zeitlupe)**](https://www.youtube.com/watch?v=pee3rH2nBnI) | 23.08.2026 | 2:15 | 101 | 6 | 0 |
| [**🐦 Vögel am Vogelhaus (Zeitlupe)**](https://www.youtube.com/watch?v=XoG5j0GHGcM) | 12.08.2026 | 3:02 | 66 | 7 | 0 |
| [**🤖 KI erkennt Haussperling am Futterhaus 🐦**](https://www.youtube.com/watch?v=GjOl43K4uUI) | 02.05.2026 | 1:53 | 152 | 6 | 1 |
| [**Haussperling in 4K – Nahaufnahme am neuen Vogelfut...**](https://www.youtube.com/watch?v=utk6eLfYg_4) | 01.05.2026 | 2:16 | 65 | 7 | 0 |
| [**Kernbeißer in 4K – Nahaufnahme am neuen Vogelfutte...**](https://www.youtube.com/watch?v=Jf6locShc_c) | 01.05.2026 | 2:22 | 65 | 6 | 1 |
| [**Stieglitz in 4K – Nahaufnahme am neuen Vogelfutter...**](https://www.youtube.com/watch?v=0QABEj8JjS0) | 10.04.2026 | 3:20 | 117 | 6 | 0 |
| [**🐦Kohlmeise am Futterhaus - Zeitlupen-Aufnahmen**](https://www.youtube.com/watch?v=-9orWyLCK3A) | 07.04.2026 | 2:23 | 60 | 5 | 0 |
| [**Haussperling und Grünling am Futterhaus - Zeitlupe...**](https://www.youtube.com/watch?v=NXworCxUw8Q) | 24.03.2026 | 2:40 | 60 | 5 | 0 |
| [**🐦 Vogel-Beobachtung mit neuem Futterhaus**](https://www.youtube.com/watch?v=Y3KsGb4NkbU) | 23.03.2026 | 0:55 | 40 | 5 | 0 |
| [**🐦 Vogel-Beobachtung von einem Star am Futterhaus**](https://www.youtube.com/watch?v=0bNoF5cutnc) | 06.03.2026 | 2:33 | 77 | 6 | 0 |
| [**🐦 Vogel-Beobachtung mit KI: Meisen, Rotkehlchen un...**](https://www.youtube.com/watch?v=1Mrq4oIzckI) | 30.11.2025 | 2:38 | 200 | 1 | 2 |
| [**3 Vogelarten live am Futterhaus - KI erkennt Kohlm...**](https://www.youtube.com/watch?v=uZm4Ao9JHoo) | 24.11.2025 | 3:10 | 193 | 6 | 1 |
| [**🐦 Wunderschönes Rotkehlchen beim Fressen \| 4K Voge...**](https://www.youtube.com/watch?v=rWkWFUeVK0o) | 31.10.2025 | 1:58 | 80 | 6 | 0 |
| [**🐦 Blaumeise beim Fressen \| KI-Kamera 120fps Zeitlu...**](https://www.youtube.com/watch?v=ew3l12TSn5k) | 28.10.2025 | 2:25 | 128 | 9 | 0 |
| [**🐦 Sumpfmeise in Zeitlupe \| Futtersuche im Vogelhau...**](https://www.youtube.com/watch?v=dORu9qs8KSA) | 20.10.2025 | 2:46 | 58 | 6 | 1 |
| [**5 Vogelarten mit Aufnahme (120fps) \| Automatische ...**](https://www.youtube.com/watch?v=k3tS0oJX7YE) | 06.10.2025 | 3:24 | 88 | 8 | 5 |
| [**🤖 KI-gesteuerte Vogelkamera \| Automatische Erkennu...**](https://www.youtube.com/watch?v=5WeZb_YVe0s) | 02.10.2025 | 5:51 | 136 | 7 | 1 |

*Automatisch aktualisiert: 02.01.2027 07:00 Uhr (Winterzeit (MEZ))*
<!-- YOUTUBE_VIDEOS_END -->

## 🔩 Hardware-Stückliste

> *Automatisch ausgelesen vom laufenden System `raspberrypi-5-ai-had` am 31. März 2026.*

### 🖥️ Einplatinencomputer

| Komponente | Details |
|---|---|
| **Board** | Raspberry Pi 5 Model B Rev 1.1 |
| **SoC** | Broadcom BCM2712 (Cortex-A76, 4 Kerne, 1,8 GHz) |
| **RAM** | 8 GB LPDDR4X *(dieses System)* · alternativ: 4 GB oder 2 GB erhältlich |
| **Netzwerk** | WLAN (Broadcom brcmfmac, 2.4/5 GHz) · Ethernet RP1 PCIe (integriert) |

### 🤖 KI-Beschleuniger (AI HAT+)

| Komponente | Details |
|---|---|
| **KI-HAT** | Raspberry Pi AI HAT+ |
| **NPU** | Hailo-8 AI Processor (PCIe Rev 01, 26 TOPS) |
| **Treiber** | `hailo_pci` (Kernel-Modul) |
| **HailoRT** | 4.23.0 (Laufzeitbibliothek + PCIe-Treiber) |
| **TAPPAS Core** | 5.1.0 |
| **Metapaket** | `hailo-all` 5.1.1 |
| **Post-Processing** | `rpicam-apps-hailo-postprocess` 1.11.1-1 |

### 📷 Kamera

| Komponente | Details |
|---|---|
| **Sensor** | Sony IMX708 Wide (integriert in Raspberry Pi High Quality Camera) |
| **Schnittstelle** | CSI-2 (integrierter Anschluss) |
| **Autofokus** | DW9807 VCM (Voice Coil Motor) |
| **Auflösung** | bis 4K · Zeitlupe 120 fps (1080p) |

### 💾 Speicher

| Komponente | Details |
|---|---|
| **Karte** | MicroSD 256 GB (238,2 GB Partition, ~31% belegt) |
| **SWAP** | zram0 2 GB (komprimierter RAM-Swap) |

### 🎙️ Audio

| Komponente | Details |
|---|---|
| **USB-Mikrofon/Soundkarte** | Texas Instruments PCM2902 Audio Codec (USB) |
| **Ausgabe** | 2× HDMI Audio (vc4-hdmi-0, vc4-hdmi-1) |

### 💿 Betriebssystem & Kernel

| Komponente | Details |
|---|---|
| **OS** | Debian GNU/Linux 13 (Trixie) |
| **Kernel** | 6.12.75+rpt-rpi-2712 (Raspberry Pi optimiert) |
| **Docker** | läuft als `pi-daemon` Container |

### 🔋 Stromversorgung

| Komponente | Details |
|---|---|
| **Powerbank** | Anker Prime Power Bank (27K, 250W) · 27.650 mAh · Bluetooth |
| **Ausgang** | 2× USB-C + 1× USB-A, 250 W gesamt (Raspberry Pi 5 braucht 27 W) |
| **Überwachung** | Akkustand im Webinterface, Warnung bei 10 %, Shutdown bei 5 % *(Neu in v2.4.0)* |

> Die Bluetooth-Überwachung funktioniert nur mit der Anker Prime 27K/250W. Andere
> Powerbanks laufen genauso, nur ohne Anzeige. Einrichtung:
> [Release Notes v2.4.0](releases/v2.4.0/RELEASE_NOTES_v2.4.0.md) (Abschnitt „Einrichtung“)

![Powerbank im Webinterface](assets/WebGUI-Powerbank.png)

---

## ✨ Features

- 🎥 **Hochauflösende Videoaufnahme** (bis zu 4K)
- 🎵 **Synchrone Audioaufnahme** über USB-Mikrofon
- 🤖 **KI-Objekterkennung** mit YOLOv8 auf dem Hailo-8: erkennt Vögel, auf Wunsch auch Menschen, Hunde und Katzen
- 🎯 **Auto-Trigger System** mit automatischer Vogelerkennung *(Neu in v1.2.0)*
- 📺 **Preview-Stream** (RTSP) für Live-Überwachung *(Neu in v1.2.0)*
- 🌐 **Netzwerk-Diagnostics** für Performance-Analyse *(Neu in v1.2.0)*
- 📊 **System-Monitoring** mit CPU-Load und Temperaturüberwachung *(Seit v1.1.9)*
- ⚡ **Performance-Optimierung** für verschiedene Aufnahmemodi *(Seit v1.1.9)*
- 🌐 **Remote-Steuerung** über Web-GUI (HTTPS, JWT + TOTP 2FA)
- 📁 **Automatische Dateiorganisation** nach Jahr/Woche
- ⚙️ **Flexible Konfiguration** über `ansible/.env` (gitignored)
- 📊 **Fortschrittsanzeige** während der Aufnahme
- 🔋 **Powerbank-Überwachung** per Bluetooth mit Warnung und automatischem Shutdown *(Neu in v2.4.0)*
- ▶️ **Aufnahmen im Browser abspielen** und Bedienung auch auf dem Handy *(Neu in v2.5.0)*
- 📈 **Verläufe in Grafana** (Akku, Temperaturen, Erkennungen, Speicher) – optional direkt auf dem Pi *(Neu in v2.5.0)*
- 📡 **Selbstheilendes WLAN** und **automatische Updates beim Systemstart** mit Boot-Prüfung vor Docker *(Neu in v2.5.1)*
- 🔌 **Stromversorgung und WLAN im Blick:** Spannung, Unterspannung, WLAN-Signal, Watchdog – und wann die Vögel kommen *(Neu in v2.6.0)*
- 🔄 **Automatische Video-/Audio-Synchronisation**
- 📱 **YouTube-Integration** mit QR-Codes für mobile Nutzer
- 🔧 **Einfache Installation** per Ansible (`build_and_deploy.sh`)
- ✅ **Automatische Konfigurationsvalidierung**
- 🎯 **Eigene AI-Modelle** trainierbar für spezifische Vogelarten

## 🎯 Web-GUI — browserbasierte Steuerung

Das System läuft als **Docker-Container auf dem Raspberry Pi** und wird vollständig über eine HTTPS-Web-Oberfläche bedient — kein lokaler Python-Client nötig.

### Architektur-Überblick

```mermaid
flowchart TD
    B["💻 Browser\nhttps://pi-host:8443/"] -->|"HTTPS · Bearer JWT"| D
    subgraph Container["🐳 Docker-Container auf dem Raspberry Pi 5"]
        D["pi_daemon_secure.py\nFlask · JWT · TOTP 2FA"]
        M["unified-camera-monitor-hailo.py\nHailo-8 NPU Detection"]
        D -->|"startet / stoppt"| M
    end
    subgraph Pipeline["📹 Aufnahme-Pipeline"]
        R["rpicam-vid + arecord\nH264 + WAV"]
        F["FFmpeg\nH264+WAV → MP4"]
        S["SSH-Sync\nzu Zielsystemen"]
        R --> F --> S
    end
    M -->|"rpicam-vid · arecord"| R
```

### Web-GUI Features

| Funktion | Beschreibung |
|----------|--------------|
| **Detection starten / stoppen** | KI-gestützte Vogelerkennung mit automatischer Aufnahme bei Trigger |
| **Manuelle Aufnahme** | Zeitgesteuerte Aufnahme (10 s bis 10 min) ohne Erkennungs-Overhead |
| **Konvertierung** | Automatische H264 → MP4 Konvertierung im Container |
| **Transfer** | SSH-Sync zu konfigurierten Zielsystemen – läuft im Hintergrund, die Erkennung arbeitet sofort weiter |
| **Abspielen** | Videos und Audio-Aufnahmen direkt im Browser ansehen *(Neu in v2.5.0)* |
| **Download** | Direkte Browser-Downloads von Aufnahmen |
| **Löschen** | Verwaltung der Aufnahmen im Container |
| **Powerbank** | Akkustand, Leistung und Temperatur der Anker-Powerbank (Bluetooth) |
| **Monitoring** | Knopf „📈 Monitoring" öffnet das Grafana-Dashboard mit Verläufen *(Neu in v2.5.0, optional)* |

### Monitoring mit Grafana *(Neu in v2.5.0)*

Zwei Zeilen in `ansible/.env` genügen, dann laufen Prometheus und Grafana als Container auf dem Pi:

```bash
PI_MONITORING=true
PI_GRAFANA_ADMIN_PASSWORD=MindestensAchtZeichen
```

Das Dashboard „Vogel-Kamera" zeigt Akkustand und Restlaufzeit, Erkennungen, Temperaturen,
Speicher und Netz. Alternativ läuft der Stack auf einem anderen Rechner im Heimnetz.
Anleitung: [monitoring/README.md](monitoring/README.md)

Seit v2.5.1 zeigt die Zeile **„System-Updates“**, ob Updates anstehen, ob ein Neustart nötig ist
und ob die Boot-Prüfung vor dem Docker-Start bestanden wurde:

![Grafana: Zeile System-Updates mit verfügbaren und gesperrten Updates, Neustart, Boot-Prüfung und Kernel](assets/Grafana-System-Updates.png)

Seit v2.6.0 zeigt das Dashboard außerdem die **Versorgungsspannung** des Pi mit Unterspannungs-Meldungen,
das **WLAN-Signal** und die Eingriffe des WLAN-Watchdogs sowie die **Aktivität nach Uhrzeit** und die
Confidence der Auslösungen.

### Screenshots

| Login | Status und Steuerung |
|-------|----------------------|
| ![Web-GUI Login](assets/WebGUI-Login.png) | ![Web-GUI Status](assets/WebGUI-Status.png) |

| Aufnahme und Bildeinstellungen | Online-Hilfe |
|--------------------------------|--------------|
| ![Web-GUI Aufnahme](assets/WebGUI-Manuelles-Video.png) | ![Web-GUI Online-Hilfe](assets/WebGUI-OnlineHilfe.png) |

| Letzte Aufnahmen | Abspielen im Browser *(Neu in v2.5.0)* |
|------------------|----------------------------------------|
| ![Web-GUI Aufnahmeliste](assets/WebGUI-Aufnahmen.png) | ![Web-GUI Player mit Rotkehlchen am Futterhaus](assets/WebGUI-Player.png) |

| Auf dem Handy | Grafana-Dashboard *(Neu in v2.5.0)* |
|---------------|-------------------------------------|
| <img src="assets/WebGUI-Mobil.png" alt="Web-GUI auf dem Handy" width="260"> | ![Grafana-Dashboard Vogel-Kamera](assets/Grafana-Dashboard.png) |

**Powerbank und System**

![Web-GUI: Akkustand der Powerbank, NPU, System und Netzwerk](assets/WebGUI-System.png)

### Deployment

```bash
# Einmalig: persönliche Konfiguration anlegen
cp ansible/.env.example ansible/.env
nano ansible/.env          # PI_HOST, PI_USER, PI_SSH_KEY eintragen

# Erstinstallation auf dem Pi
./ansible/build_and_deploy.sh --install

# Update nach Code-Änderungen
./ansible/build_and_deploy.sh --update
```

## 📸 Hardware-Galerie

**Modulare Kamera-Lösung:**
![Vogelhaus Modell 2025-01](assets/vogelhaus-kamera-komplett.png)  

*Flexible Platzierung für optimale Aufnahmen*

![Vogelhaus Modell 2026-01](assets/vogelhaus-kamera-solo-neu-4.png)  

*Aktuelles Vogelhaus mit Kamera – [Druckdaten auf MakerWorld](https://makerworld.com/de/models/3958284-bird-feeder-with-ai#profileId-4612910)*

**Live-Aufnahmen & Community:**
![YouTube Kanal Impression](assets/Kohlmeise.png) 

*Echte Vogelbeobachtungen auf YouTube*

> 🖨️ **Zum Nachbauen:**
> - **Aktuelles Modell 2026-01:** Druckdaten auf MakerWorld – [Bird Feeder with AI](https://makerworld.com/de/models/3958284-bird-feeder-with-ai#profileId-4612910)
> - **Vorgängermodell 2025:** CAD-Dateien (STEP) im Verzeichnis [`3d-konstruktion/`](3d-konstruktion/)

## 🤖 KI-Objekterkennung mit YOLOv8

### Standard: Vogelerkennung auf dem Hailo-8

Die KI-Erkennung läuft **im Docker-Container auf dem Pi** — keine lokale Installation nötig. Aktivierung über die Web-GUI oder Ansible-Deployment.

**Eigenschaften:**
- ✅ YOLOv8 auf der Hailo-8 NPU: 25 fps bei weniger als 5 % CPU-Last
- ✅ Allgemeines Modell (COCO): erkennt Vögel, auf Wunsch auch Menschen, Hunde und Katzen
- ℹ️ Vogelarten unterscheidet es nicht. Die Art bestimmen [vogel-video-analyzer](https://github.com/kamera-linux/vogel-video-analyzer) und eigene Modelle anhand der Aufnahmen (siehe unten)

### Erweitert: Eigene Vogelarten-Modelle trainieren
Das System unterstützt das Training eigener AI-Modelle für spezifische Vogelarten:

🎯 **Häufige deutsche Gartenvögel**: Amsel, Blaumeise, Kohlmeise, Rotkehlchen, Buchfink...

#### 🚀 Erweiterte KI-Training (Optional)

Für spezialisierte Vogelarten-Modelle:
- 📦 **vogel-model-trainer:** [PyPI](https://pypi.org/project/vogel-model-trainer/) - Professionelles Training-Tool
- 📋 **Anleitung:** [`docs/ANLEITUNG-EIGENES-AI-MODELL.md`](docs/ANLEITUNG-EIGENES-AI-MODELL.md)

#### 🤖 **Vortrainierte Vogelarten-Modelle**

**Empfohlene Hugging Face Modelle für deutsche Vogelarten:**

🔗 **[kamera-linux/german-bird-classifier-v2](https://huggingface.co/kamera-linux/german-bird-classifier-v2)** ⭐ **Empfohlen**
- Neueste Version mit verbesserter Genauigkeit
- Trainiert auf 8 häufigen deutschen Vogelarten
- Optimiert für Vogelfütterungen

🔗 **[kamera-linux/german-bird-classifier](https://huggingface.co/kamera-linux/german-bird-classifier)** (v1, Legacy)
- Erste Version des Modells
- Weiterhin funktional, aber v2 wird empfohlen

```bash
# Verwendung mit vogel-model-trainer
vogel-trainer classify --species-model kamera-linux/german-bird-classifier-v2 ~/images/

# Verwendung mit vogel-video-analyzer
pip install vogel-video-analyzer
vogel-analyze --identify-species --species-model kamera-linux/german-bird-classifier-v2 video.mp4
```

Mehr Informationen: [`docs/AI-MODELLE-VOGELARTEN.md`](docs/AI-MODELLE-VOGELARTEN.md)

#### 📋 **Alternative: Lokale Training-Tools (Legacy)**

📋 **Manuelle Anleitung**: [`docs/ANLEITUNG-EIGENES-AI-MODELL.md`](docs/ANLEITUNG-EIGENES-AI-MODELL.md)

🛠️ **Basis-Tools**: [`ai-training-tools/`](ai-training-tools/) - Legacy Training-Scripts für fortgeschrittene Nutzer

#### 🎯 **Eigenes Modell im Docker-Container verwenden**

Das eigene Modell wird per `ansible/group_vars/all/vars.yml` referenziert und beim Deployment in den Container kopiert. Details: [`docs/ANLEITUNG-EIGENES-AI-MODELL.md`](docs/ANLEITUNG-EIGENES-AI-MODELL.md)

## 🛠️ Voraussetzungen

### Hardware
- Raspberry Pi 5 mit Kamera-Modul (IMX708 Wide empfohlen)
- USB-Mikrofon für Audioaufnahme
- Stabile Netzwerkverbindung (Gigabit LAN empfohlen)

### Software auf dem lokalen Rechner (deploy-PC)
- **Docker** (für den Build des Container-Images)
- **Ansible** (`ansible-playbook`)
- **Python** (für Ansible-Skripte, 3.8+)

### Software auf dem Raspberry Pi (wird automatisch per Ansible installiert)
- **Raspberry Pi OS Trixie (Debian 13)**
- **Docker** (Ansible richtet das ein)
- **rpicam-apps**, **FFmpeg**, **ALSA**

### Deployment Setup (einmalig)
```bash
# 1. Konfigurationsdatei aus Vorlage erstellen (.env wird nicht versioniert)
cp ansible/.env.example ansible/.env
nano ansible/.env     # PI_HOST, PI_USER, PI_SSH_KEY, VAULT_PASS_FILE eintragen

# 2. Erstinstallation
./ansible/build_and_deploy.sh --install

# 3. Web-GUI öffnen
# https://<PI_HOST>:8443/
```

## 📂 Projektstruktur

```
vogel-kamera-linux/
├── ansible/                          # 🚀 Deployment & Konfiguration
│   ├── group_vars/all/               #    Variablen + Vault (Secrets)
│   ├── inventory/hosts.yml           #    Raspberry Pi (Alias: pi-camera)
│   ├── playbooks/                    #    deploy.yml · update.yml · setup-build-host.yml
│   ├── roles/                        #    build-host · docker · firewall · hardening · monitoring · pi-daemon · ssl
│   ├── build_and_deploy.sh           #    ⭐ Haupt-Skript (--install / --update / --e2e)
│   └── ansible.cfg
│
├── unified-monitor-client/           # 🐳 Docker-Container (Hauptsystem)
│   ├── web/                          #    Web-GUI (index.html · app.js · app.css · Logo)
│   ├── pi_daemon_secure.py           #    ⭐ Flask HTTPS-Daemon (JWT + TOTP) – Startpunkt
│   ├── pi_daemon/                    #    Daemon-Code (api, camera, settings, …)
│   ├── tests/                        #    pytest (CI)
│   ├── requirements_daemon.txt
│   └── README.md / SETUP_GUIDE.md
│
├── raspberry-pi-scripts/             # 🍓 Detection-Skripte (laufen im Container)
│   ├── unified-camera-monitor-hailo.py         # ⭐ Hailo-8 NPU Detection (rpicam-hello)
│   ├── unified-camera-monitor-detect-only.py   #    CPU-YOLO Detection (Legacy)
│   ├── requirements-pi.txt
│   └── HAILO-README.md
│
├── docker/                           # 🐳 Dockerfile (ARM64, python:3.13-slim-trixie)
│
├── monitoring/                       # 📈 Prometheus + Grafana (Dashboard, Compose für externen Rechner)
│
├── docs/                             # 📚 Dokumentation
│   ├── i18n/                         #    Kurzfassungen: English · 日本語 (Verweis aufs Haupt-README)
│   ├── ARCHITEKTUR.md
│   ├── SECURITY.md
│   ├── AI-MODELLE-VOGELARTEN.md
│   └── ANLEITUNG-EIGENES-AI-MODELL.md
│
├── releases/                         # 📋 Release-Archiv
│   ├── v2.2.3/                       #    ← aktuelle Version
│   ├── v2.2.2/ … v1.1.1/            #    ältere Versionen
│   └── README.md
│
├── assets/                           # 📸 Bilder & Screenshots
│   ├── WebGUI-Login.png
│   ├── WebGUI-Status.png
│   ├── WebGUI-Manuelles-Video.png
│   ├── WebGUI-OnlineHilfe.png
│   └── vogelhaus-kamera-*.png
│
├── scripts/                          # 🔧 Versions- & Release-Skripte
│   ├── version.py
│   ├── release_workflow.py
│   └── update_version.py
│
├── ai-training-tools/                # 🤖 KI-Trainings-Tools (optional)
│   ├── train_bird_model.py
│   ├── extract_frames.py
│   └── vogel-model-trainer/
│
├── python-toolbox/                   # 🐍 Python-Tools
│   └── vogel-video-analyzer/         #    Video-Analyse (Git Submodule)
│
├── git-automation/                   # 🔐 Git-Automatisierung (AES-256)
│   └── git_automation.py
│
├── wiki-sync/                        # 📚 GitHub-Wiki Synchronisation
├── 3d-konstruktion/                  # 🔧 CAD-Dateien (STEP) Vorgängermodell 2025
├── legacy/                           # 📦 Archiviert (< v2.2, SSH-basierter Client)
├── veranstaltungen/                  # 🎤 Event-Management
│
├── CHANGELOG.md
├── VERSION                           # 2.2.3
└── README.md
```

> ⭐ = Hauptsystem-Einstiegspunkte

## 🚀 Schnellstart: 3 Schritte

### 1️⃣ Repository klonen
```bash
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux
```

### 2️⃣ Konfiguration anlegen (einmalig, wird NICHT versioniert)
```bash
# Vorlage kopieren und eigene Werte eintragen
cp ansible/.env.example ansible/.env
nano ansible/.env
```

**Wichtige `.env`-Parameter:**
```bash
PI_HOST=raspberry-pi.local      # Hostname oder IP des Raspberry Pi
PI_USER=pi                       # SSH-Benutzername auf dem Pi
PI_SSH_KEY=~/.ssh/id_rsa_pi     # Pfad zum SSH Private Key
VAULT_PASS_FILE=~/.pi-vault-pass # Ansible Vault Passwort-Datei
```

### 3️⃣ Deployment starten
```bash
# Erstinstallation (Docker + Daemon + TLS-Zertifikate)
./ansible/build_and_deploy.sh --install

# Nach Code-Änderungen: Container aktualisieren
./ansible/build_and_deploy.sh --update

# Web-GUI öffnen
# https://<PI_HOST>:8443/
```

📚 **Mehr Details:** [`unified-monitor-client/SETUP_GUIDE.md`](unified-monitor-client/SETUP_GUIDE.md)


---

## 📚 Weitere Dokumentation

- **[unified-monitor-client/README.md](unified-monitor-client/README.md)** - Web-API und Container-Dokumentation
- **[unified-monitor-client/SETUP_GUIDE.md](unified-monitor-client/SETUP_GUIDE.md)** - Deployment-Anleitung (Ansible)
- **[CHANGELOG.md](CHANGELOG.md)** - Vollständige Versionshistorie
- **[raspberry-pi-scripts/UNIFIED-MONITOR-README.md](raspberry-pi-scripts/UNIFIED-MONITOR-README.md)** - Detection-Skript
- **[docs/SECURITY.md](docs/SECURITY.md)** - Sicherheitsrichtlinien

## 📁 Dateiorganisation

Videos werden automatisch organisiert:

```mermaid
graph LR
    V["📁 ~/Videos/Vogelhaus/"] --> A["🤖 AI-HAD/\nHauptaufnahmen mit AI"]
    V --> Z["🎬 Zeitlupe/\nSlow-Motion Videos"]
```

## 🔧 Troubleshooting

```bash
# Diagnose
cd unified-monitor-client && python3 diagnose_remote_system.py

# SSH Test
ssh -i ~/.ssh/your-ssh-key <your-username>@your-raspberry-pi

# Audio-Devices
arecord -l
```

## 📄 Lizenz

MIT License - siehe [LICENSE](LICENSE)

## 🤝 Beitragen

1. Fork Repository
2. Feature-Branch erstellen  
3. Pull Request erstellen

## 📞 Support

- 💬 [GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- 🐛 [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- 📺 [YouTube Channel](https://www.youtube.com/@vogel-kamera-linux)

---

**Version:** v2.6.0 (16. November 2026) | **Status:** Produktionsreif ✅  
**Raspberry Pi 5 AI HAT+ · Hailo-8 NPU · Debian Trixie (13) | Docker Web-API | JWT + TOTP 2FA | Powerbank-Überwachung (Bluetooth) | Security-Audit 11/2026**
