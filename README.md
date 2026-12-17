# Autostart Inspector

**Expose. Explore. Explain.**

Autostart Inspector is a read-only inspector for Linux automatic-start and scheduled-launch configuration. It brings several distinct startup mechanisms into one inventory while keeping the mechanism and source of each entry visible.

Current release: **0.0.6**

Repository: <https://github.com/linspectacles/autostart-inspector>

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/applets/autostart-inspector.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/applets/autostart-inspector.png"
      alt="Autostart Inspector screenshot"
      width="900"
    >
  </a>
</p>

## Overview

Autostart Inspector answers a focused question: **what is configured to start automatically or on a schedule, and through which Linux mechanism?**

Autostart Inspector is inspired in part by **Microsoft Sysinternals Autoruns**: the shared idea is to bring otherwise scattered automatic-start mechanisms into one inspectable inventory. The implementation remains Linux-native, using systemd, XDG autostart, cron/anacron and supported legacy startup mechanisms.

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- Enabled systemd **system services and timers**.
- Enabled systemd **user services and timers** for the current user.
- XDG desktop-session autostart entries from user and system autostart directories.
- System cron configuration, periodic cron directories, and the current user's `crontab -l`.
- Anacron configuration and legacy `rc.local` / SysV `S*` startup links where present.
- Search and Category filtering operate on the acquired inventory and do not trigger new acquisition.
- Automatic scanning is optional and defaults off on first use; manual mode exposes **Scan / Scan Again**.

## Data sources and acquisition

- `systemctl list-unit-files --state=enabled,enabled-runtime` and read-only `systemctl show` metadata.
- `systemctl --user ...` equivalents where the current user's manager is available.
- `$XDG_CONFIG_HOME/autostart/*.desktop` and `$XDG_CONFIG_DIRS/autostart/*.desktop`.
- `/etc/crontab`, `/etc/cron.d/*`, periodic cron directories, and current-user `crontab -l`.
- `/etc/anacrontab`.
- `/etc/rc.local`, `/etc/rc.d/rc.local`, `/etc/rc?.d/S*`, and `/etc/rc.d/rc?.d/S*`.

Systemd, desktop-entry, cron and legacy startup sources are inspected separately; an unavailable source is not silently replaced by another inventory.

## Interface

Autostart Inspector follows the LinSpectacles inventory + **Metadata Details** pattern where applicable: an acquired inventory remains separate from the details for the selected record, and search/filter controls operate on the data the applet has actually collected.

**Options** provides **Appearance**, **Sources**, **Export**, and **About**.

## Read-only and scope boundaries

The inventory reports configuration visible to the current user; it does not claim that an entry successfully executed. Disabled systemd unit files are not added merely because they exist, static dependency-only units are not guessed into the inventory, and other users' protected crontabs are not read. The applet never enables, disables, edits, starts, stops or executes an entry.

## Useful keyboard shortcuts

| Command | Shortcut |
| --- | --- |
| Show / hide Metadata Details | `F3` |
| Toggle Horizontal / Vertical details | `Ctrl+L` |
| Repeat current scan | `Shift+F5` |
| Toggle automatic scan | `Ctrl+Shift+F5` |
| Options | `Ctrl+/` |

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

The standalone launcher imports the `linspectacles_autostart_inspector` package. If your extracted source folder has a different name (for example, `autostart-inspector-main` after downloading from GitHub), rename it to `linspectacles_autostart_inspector` first. Run the following commands from its parent directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python3 linspectacles_autostart_inspector/standalone.py
```

## LinSpectacles Hub

This applet can run independently, but it can also be installed and used inside **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**.

LinSpectacles Hub is the optional workbench for the LinSpectacles applet family. It provides shared applet discovery, navigation and management while each inspector remains independently runnable.

To install a portable or user applet through the Hub, open **Configuration... → Applets** and add the applet ZIP. Once discovered, the applet can be enabled and opened from the Hub navigation.

System-installed applets are discovered by the Hub from its system applet store and remain managed by the system package manager.

## Source layout and LinSpectacles integration

The applet source is contained in:

```text
linspectacles_autostart_inspector/
├── __init__.py
├── applet.json
├── LICENSE
├── README.md
├── standalone.py
└── autostart_inspector/
    ├── __init__.py
    ├── _support.py
    ├── applet.py
    ├── collector.py
    └── icon.png
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

Autostart Inspector saves the automatic scan preference and Metadata Details visibility and layout.

Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
- LinSpectacles Fedora COPR: <https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/>
- Repository: <https://github.com/linspectacles/autostart-inspector>
- Issues: <https://github.com/linspectacles/autostart-inspector/issues>

<p align="center">
  <a href="https://github.com/linspectacles/autostart-inspector">
    <img
      src="autostart_inspector/icon.png"
      alt="Autostart Inspector"
      width="256"
    >
  </a>
</p>
