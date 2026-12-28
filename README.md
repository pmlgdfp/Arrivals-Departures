# Arrivals Departures

The CDM lists of arrivals and departures.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest) · [Manual in PDF](manual/Arrivals-Departures-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Arrivals-Departures/total?label=downloads)

![Arrivals Departures](images/cover.png)

## Install and use, in short

1. Download [`Arrivals-Departures-Quick.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. The program opens and stays on the desktop. It follows by itself the airport where you are connected in EuroScope.
3. Without installing: download only [`Arrivals-Departures.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.exe) and open it.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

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

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Arrivals-Departures-Quick.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Arrivals-Departures-Setup.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Arrivals-Departures.zip`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.zip) | Everything in a folder, with this manual and the licences. |
| [`Arrivals-Departures.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.exe) | The program. It opens in an Edge or Chrome window. |
| [`Arrivals-Departures.html`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.html) | The same page, to open in the browser. |
| [`Arrivals-Departures.dll`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.dll) | Small plug-in that tells at which airport you are. |

### The quick way

1. Close EuroScope.
2. Double-click **Arrivals-Departures-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, the program opens. It stays on the desktop and in the Start menu, and follows the airport where you are connected in EuroScope.

> [!TIP]
> To take it out, open **Arrivals-Departures-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way and by hand

1. Open **Arrivals-Departures-Setup.exe** and press **Install**, or download only **Arrivals-Departures.exe** to wherever you want.
2. To make it follow your airport, copy **Arrivals-Departures.dll** to the **Plugins** folder of your vACC and load it in **OTHER SET** > **Plug-ins...** > **Load**.

### Removing

Open **Arrivals-Departures-Quick.exe** again and answer **Yes**, or use **Uninstall** in the Windows apps.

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

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
