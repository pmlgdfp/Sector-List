# Sector List

All the flights of your sector in one list.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Sector-List/releases/latest) · [Manual in PDF](manual/Sector-List-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Sector-List/total?label=downloads)

![Sector List](images/sector-list.png)

## Install and use, in short

1. Download [`Sector-List-Quick.exe`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRSECT` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Sector List** shows the flights in your sector and those that are arriving.

### What it is for

- See what you have and what comes next.
- Assign STAR and runway from the list.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Sector-List/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Sector-List-Quick.exe`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Sector-List-Setup.exe`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Sector-List.zip`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Sector-List.dll`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Sector-List-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Sector List** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Sector-List-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Sector-List-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Sector-List.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### The list that was there

The quick way and the installer close the same list that the package of the vACC opens. By hand, close it yourself in its corner: EuroScope remembers it.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Sector-List.dll**.
3. Click **Sector List** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Sector-List-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Sector-List-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Sector List**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The Sector List

![The Sector List](images/sector-list-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the window. The square on the right closes it. |
| **2** | **ALL Flts** is the filter. **RE-ENTRY (n)** are flights already handed over that enter the sector again. |
| **3** | Column headers. |
| **4** | One flight per line. The colours are in the table. |

### The columns

| Name | Meaning |
|---|---|
| **C/S** | Callsign. |
| **ETN / PEL** | Time and level of entry. |
| **COPN** | Entry coordination point. |
| **ATYP** | Aircraft type. |
| **CFL** | Cleared level. |
| **SID / ADES** | Departure (or **RWY HDG**) and destination. |
| **N1** | Next sector. |
| **ETA** | Estimated time of arrival. |
| **STAR / ARWY** | Arrival and runway. |
| **OP_TEXT / TEXT2** | Texts of the flight. |

### The colours

| Colour | Meaning |
|---|---|
| White | The flight is yours. |
| Light green | It is coordinated with you. |
| Dark green | It is only notified. |
| STAR and runway in bright green | Nobody has assigned them yet. |

## Step by step

### Opening and closing

1. Type `.LFRSECT` and press <kbd>Enter</kbd>. The list appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

### Assigning STAR and runway

1. Click the **STAR** or **ARWY** column of the flight.
2. Choose in the list. The bright green changes to the colour of the flight.

### Working with the list

1. **View** chooses whether the header is shown and which columns you see. **Default** goes back to the start.
2. **Font** changes the letter size: **Small**, **Medium** or **Large**.
3. The next word is the order. Click it to choose another one.
4. **Reduced** shows the short list.
5. A word in blue means that the filter or the order is not the usual one.

## Commands

| Command | What it does |
|---|---|
| `.LFRSECT` | Opens or closes the list. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Sector-List/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Sector-List
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
