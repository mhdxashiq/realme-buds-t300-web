# realme Buds T300 web app

An unofficial realme Link alternative for the realme Buds T300. Change noise control, equalizer and touch controls from Chrome or Edge on your PC, with no Android app needed.

**[Open the web app](https://mhdxashiq.github.io/realme-buds-t300-web/)**

## What it can do

- Show the battery level of each earbud
- Switch between noise cancelling, off and transparency
- Change the equaliser, spatial audio, volume enhancer and game mode
- Choose what double tap, triple tap and touch and hold do on each earbud
- Light and dark theme

## How to use it

1. Pair the earbuds with your computer in Bluetooth settings.
2. Take them out of the case.
3. Open [the web app](https://mhdxashiq.github.io/realme-buds-t300-web/) in Chrome or Edge and click **Connect**.
4. Pick the T300 in the list. Next time the page connects by itself.

No earbuds nearby? Click **View demo**.

## Where it works

| Device | Works? |
|---|---|
| Windows, macOS, Linux | Yes, in Chrome or Edge. Developed on Windows; macOS and Linux are untested. |
| Android | Needs Chrome 138 or newer, with **Nearby devices** allowed for Chrome. Not confirmed with the T300 yet. |
| iPhone, iPad | No. Their browsers do not support Web Serial. |

The settings are changed on the earbuds themselves, so you can set them on a computer and then use the earbuds with your phone.

## Run it on your computer

The app is one file, `index.html`, with nothing to install or build. Start a local server in this folder:

```
python -m http.server 8000 --bind 127.0.0.1
```

Then open <http://localhost:8000>.

## How it works

The page talks to the earbuds over Bluetooth with the [Web Serial API](https://developer.chrome.com/blog/serial-over-bluetooth). The commands were worked out from a Bluetooth log of the official app and are described in [PROTOCOL.md](PROTOCOL.md). The page sends no data to any server.

## Disclaimer

This is an unofficial hobby project. It is not made or supported by realme, and it is not connected to the realme Link app. Use it at your own risk.

## License

[MIT](LICENSE)
