# Sailfish IDE HiDPI Scaling

**Status:** Verified  
**Last verified:** 2026-08-13

On a 4K or other HiDPI display, the Sailfish IDE interface may appear too small. The Sailfish IDE is Qt-based, so Qt's application scale factor can be used without changing the scaling of the rest of the desktop.

## Test scaling temporarily

Start the IDE with a 150% Qt scale factor:

```bash
QT_SCALE_FACTOR=1.5 ~/SailfishOS/bin/qtcreator
```

Useful values include:

- `1.5` for 150%
- `2` for 200%

On the tested 4K setup, `1.5` provided a comfortable UI size.

## Find the Sailfish IDE launcher

```bash
find ~/.local/share/applications ~/SailfishOS -name '*.desktop' 2>/dev/null | grep -i sailfish
```

The Sailfish IDE launcher was installed at:

```text
~/.local/share/applications/SailfishSDK-qtcreator.desktop
```

Inspect its launch command:

```bash
grep '^Exec=' ~/.local/share/applications/SailfishSDK-qtcreator.desktop
```

A typical result looks like:

```text
Exec=env RESOURCE_NAME='SailfishSDK-qtcreator' /home/<user>/SailfishOS/bin/qtcreator
```

## Make 150% scaling permanent

Edit the `Exec=` line and add `QT_SCALE_FACTOR=1.5` immediately after `env` while preserving the existing executable path and other environment variables.

Change:

```text
Exec=env RESOURCE_NAME='SailfishSDK-qtcreator' /home/<user>/SailfishOS/bin/qtcreator
```

To:

```text
Exec=env QT_SCALE_FACTOR=1.5 RESOURCE_NAME='SailfishSDK-qtcreator' /home/<user>/SailfishOS/bin/qtcreator
```

Then verify the launcher:

```bash
grep '^Exec=' ~/.local/share/applications/SailfishSDK-qtcreator.desktop
```

After this change, the Sailfish IDE can be started normally from the desktop application menu with 150% scaling.

## Scope

This changes the scale factor for the Sailfish IDE launcher only. It does not change GNOME, KDE or system-wide display scaling.
