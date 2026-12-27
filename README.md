# Arrivals Departures

The CDM lists of arrivals and departures.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Arrivals-Departures-Manual-EN.pdf)

![Arrivals Departures](images/cover.png)

## Install and use, in short

1. Download [`Arrivals-Departures.exe`](download/Arrivals-Departures.exe?raw=true) and open it. It does not need installation.
2. To make it follow the airport where you are connected, copy [`Arrivals-Departures.dll`](download/Arrivals-Departures.dll?raw=true) to the **Plugins** folder of your vACC and load it in **OTHER SET** > **Plug-ins...** > **Load**.

## Introduction

### What it is

**Arrivals Departures** shows the arrivals and departures of the airport in two lists, with the CDM times.

### What it is for

- Follow the times of each flight on a second screen.

### What you need

- Windows 10 or 11 and an internet connection.
- EuroScope 3.2 is only needed to follow your airport by itself.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Arrivals-Departures-Setup.exe`](download/Arrivals-Departures-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`Arrivals-Departures.zip`](download/Arrivals-Departures.zip?raw=true) | Everything in a folder, with this manual and the licences. |
| [`Arrivals-Departures.exe`](download/Arrivals-Departures.exe?raw=true) | The program. It opens in an Edge or Chrome window. |
| [`Arrivals-Departures.html`](download/Arrivals-Departures.html?raw=true) | The same page, to open in the browser. |
| [`Arrivals-Departures.dll`](download/Arrivals-Departures.dll?raw=true) | Small plug-in that tells at which airport you are. |

### Step by step

1. Open **Arrivals-Departures-Setup.exe** and press **Install**, or download only **Arrivals-Departures.exe** to wherever you want.
2. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. To make it follow your airport, copy **Arrivals-Departures.dll** to the **Plugins** folder of your vACC and load it in **OTHER SET** > **Plug-ins...** > **Load**.

### Removing

Delete the folder of the program, or use **Uninstall** in the Windows apps. It does not touch the EuroScope files.

## The window

### The two lists

![The two lists](images/arrivals-departures-numbered.png)

| No. | What it is |
|---|---|
| **1** | Top bar: airport, runway and state. |
| **2** | Arrivals: en route at the top, landed at the bottom. |
| **3** | Departures still to leave. |
| **4** | Departures that have left. |

## Step by step

### Using it

1. Open **Arrivals-Departures.exe**.
2. Click the name of the airport to choose another one.
3. <kbd>F11</kbd> changes to full screen.

## If something goes wrong

| Problem | What to do |
|---|---|
| Windows does not let you open the file. | Right-click the file > **Properties** > tick **Unblock** > **OK**. |
| It shows another airport. | Click the name of the airport and choose **Automatic**, or the one you want. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Arrivals-Departures/issues).

## Source code

The program is in [`src`](src) (`python3 build.py` makes the `.exe` and the `.html`, with `pip install ziglang`) and the small plug-in in [`plugin`](plugin).

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
