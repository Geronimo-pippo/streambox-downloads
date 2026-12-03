# StreamBox

**StreamBox is a TV app for watching movies, TV series, and live channels on a Raspberry Pi 3 B+.** It boots directly into a TV interface from a microSD card. With an HDMI-CEC compatible TV, you can navigate and control playback using your TV remote.

## Features

- Browse movie and TV collections, search for titles, and see recent additions to streaming catalogs.
- Discover featured titles in the home carousel.
- Watch live TV from the dedicated section.
- Pause, seek, and select audio and subtitles when available. Save titles to your library and resume where you left off.

Streaming requires an internet connection. Catalogs and availability depend on the sources.

## Download the preview

- [Download Preview 2 (.img.xz, 1.12 GB)](https://github.com/Geronimo-pippo/streambox-downloads/releases/download/v1.1.0-preview.2/streambox-pi3b-plus-public-20261202.img.xz)
- [Preview 2 release notes and SHA-256 checksum](https://github.com/Geronimo-pippo/streambox-downloads/releases/tag/v1.1.0-preview.2)
- [All releases](https://github.com/Geronimo-pippo/streambox-downloads/releases)

This preview is for the **Raspberry Pi 3 B+**. The app menus are currently in Italian.

## Install on a microSD card

1. Download the `.img.xz` file from the release. Raspberry Pi Imager can open it directly.
2. Insert a microSD card of at least **8 GB** (16 GB recommended). Back up anything you want to keep. **Writing the image erases the card.**
3. Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/), choose **Use custom** in the operating system picker, and select the downloaded `.img.xz` file.
4. Select the microSD card as the destination. Double-check the device name and capacity, then wait for Imager to finish writing and verifying.
5. Eject the card, insert it into the powered-off Raspberry Pi, then connect HDMI and power. Wait for the StreamBox home screen.

To set up Wi-Fi, open **Impostazioni → Rete Ethernet e Wi-Fi → Cerca reti Wi-Fi** (**Settings → Ethernet and Wi-Fi → Scan for Wi-Fi networks**).

## Support StreamBox

StreamBox is free to download. If you find it useful and would like to support development, you can make a voluntary donation.

**Receiving address (Bitcoin network)**

`bc1qsgh2qea8xcw3ah9r4aju3jhyxlnk6m4kdy29xn`

![QR code for donating to StreamBox on the Bitcoin network](assets/donazioni-bitcoin.png)
