# Installing NUT on Arch Linux and its derivatives

[Network UPS Tools (NUT)](https://networkupstools.org/) lets your computer read a UPS's status and shut down cleanly when its available power becomes critical. Arch Linux provides NUT in its official repositories, including the drivers, monitoring tools and systemd integration needed for a typical installation.

This guide sets up **one computer powered by a USB-connected UPS**. The driver, data server and shutdown monitor all run on that computer; network access is kept local.

The same approach applies to Arch derivatives that use systemd and compatible NUT packaging. Check your distribution's package version and service files: release timing and packaging can differ. Distributions using another init system need their own service instructions.

**On this page:** [Install](#1-install-the-package) | [Configure](#2-configure-your-ups) | [Start](#3-start-nut) | [Verify](#4-verify-monitoring) | [Troubleshoot](#troubleshooting) | [Further options](#further-options)

## Before you begin

- Check your UPS in the [Hardware Compatibility List](https://networkupstools.org/stable-hcl.html) and read the manual page for its recommended driver.
- Connect the computer to a battery-backed UPS outlet and connect the UPS's USB **data cable** to the computer. An outlet marked surge protection only will not provide backup power.
- Use a terminal with `sudo` access. If replacing another UPS service, arrange for it to release the USB device before starting NUT.
- If NUT is already configured, back up `/etc/nut` and adapt the examples below rather than replacing your existing configuration.

NUT has three parts:

| Component | What it does | Configuration |
| --- | --- | --- |
| Driver | Communicates with the UPS | `/etc/nut/ups.conf` |
| `upsd` | Makes the driver's readings available to clients | `/etc/nut/upsd.conf`, `/etc/nut/upsd.users` |
| `upsmon` | Monitors the power supply and initiates shutdown | `/etc/nut/upsmon.conf` |

Reading UPS data is useful, but **`upsmon` is the component that protects the computer with an automatic shutdown**.

## 1. Install the package

Update the system and install NUT together:

```sh
sudo pacman -Syu nut
```

This uses Arch's normal full upgrade process; avoid refreshing the package databases with `pacman -Sy nut` without upgrading the system. Follow your distribution's update guidance if it differs from Arch's.

Check the installed version:

```sh
pacman -Q nut
```

The package provides the `nut` system account and group, configuration files under `/etc/nut`, drivers under `/usr/lib/nut`, USB permission rules and systemd units. You do not need to create the account or copy example service files yourself.

## 2. Configure your UPS

Edit the packaged files with `sudoedit`, keeping their comments for reference. The examples use `myups` as the UPS name and `monuser` as a NUT monitoring account.

### Choose the operating mode

In `/etc/nut/nut.conf`, change the existing `MODE` line to:

```ini
MODE=standalone
```

This describes the local driver, server and monitor arrangement. The systemd services are enabled separately below.

### Select the driver

Scan connected USB devices:

```sh
sudo nut-scanner -U
```

Use its suggested configuration together with the compatibility list and driver manual. Many USB UPSes use `usbhid-ups`, but USB connectivity alone does not identify the right driver.

For a UPS supported by `usbhid-ups`, add this section to `/etc/nut/ups.conf`:

```ini
[myups]
    driver = usbhid-ups
    port = auto
    desc = "UPS supplying this computer"
```

Keep the scanner's relevant device selectors, such as a serial number, if needed to identify your UPS. With multiple USB UPSes, use the selected driver's matching options so each section selects exactly one device. For driver details, run `man usbhid-ups` or the manual for your chosen driver.

### Keep the data server local

In `/etc/nut/upsd.conf`, use this active `LISTEN` line for the local setup:

```ini
LISTEN 127.0.0.1 3493
```

Remove or comment out other active `LISTEN` lines if adapting an existing configuration. This limits access to the local computer; the examples below use the same address.

### Create the monitoring account

Add the following to `/etc/nut/upsd.users`:

```ini
[monuser]
    password = REPLACE_WITH_A_LONG_RANDOM_PASSWORD
    upsmon primary
```

Replace the placeholder with a unique password, using the same value in the next file. A long random value containing letters and digits avoids quoting complications. This is a NUT account, separate from Linux user accounts. It needs the `upsmon primary` permission; additional `SET` or instant-command permissions are unnecessary.

### Configure automatic shutdown

In `/etc/nut/upsmon.conf`, add the `MONITOR` line and check the other settings below. Update existing directives instead of adding duplicates:

```text
MONITOR myups@127.0.0.1 1 monuser REPLACE_WITH_A_LONG_RANDOM_PASSWORD primary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POWERDOWNFLAG /run/nut/killpower
```

The `1` and `MINSUPPLIES 1` describe a computer that needs this one power supply. `primary` identifies the monitor responsible for coordinating shutdown of this UPS. Leave the other packaged settings in place unless your installation needs different behaviour.

`SHUTDOWNCMD` above is the Arch package's shutdown command. The flag is placed under `/run` so it cannot survive a reboot, following [NUT's power-off flag guidance](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#_power_off_flag_file). The package already includes the shutdown hook that checks this flag through `upsmon -K`; no additional shutdown script is needed.

Protect the two files containing credentials:

```sh
sudo chown root:nut /etc/nut/upsd.users /etc/nut/upsmon.conf
sudo chmod 640 /etc/nut/upsd.users /etc/nut/upsmon.conf
```

## 3. Start NUT

> [!IMPORTANT]
> Starting the monitor enables automatic shutdown when NUT considers the configured power supply critical. Save your work and resolve existing UPS or battery faults before proceeding.

Enable the driver enumerator, driver target, server and monitor, then start NUT's umbrella target:

```sh
sudo systemctl enable nut-driver-enumerator.service nut-driver.target nut-server.service nut-monitor.service
sudo systemctl enable --now nut.target
```

The enumerator reads `ups.conf` and creates a driver service for each configured UPS. For `[myups]`, this is normally `nut-driver@myups.service`. Let systemd manage it; do not also start a second driver manually with `upsdrvctl start`.

Check the driver mapping and running services:

```sh
sudo upsdrvsvcctl list
systemctl --no-pager status nut-driver@myups.service nut-server.service nut-monitor.service
```

The enumerator is a one-shot service, so it can show `inactive (dead)` after completing successfully. Check its exit result and logs rather than expecting it to remain running.

## 4. Verify monitoring

Read the UPS data and status:

```sh
upsc myups@127.0.0.1
upsc myups@127.0.0.1 ups.status
```

Check that the reported model matches your UPS and the readings are plausible. `OL` means utility power is online; `OB` means the UPS is on battery. Status can contain several tokens, such as `OL CHRG`.

Then check the monitor's journal:

```sh
sudo journalctl -b -u nut-monitor.service --no-pager
```

Look for successful startup and no continuing authentication, connection or stale-data errors. `upsc` can read status without the monitoring password, so successful `upsc` output alone does not verify `upsmon` authentication.

After your next planned reboot, repeat the service and status checks to confirm that NUT starts automatically.

These checks confirm status reporting and monitor connectivity. Before relying on the installation, plan a controlled test of the complete shutdown and recovery sequence using [NUT's shutdown testing guidance](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#Testing_shutdowns). Account for every device powered by the UPS. A forced-shutdown command can stop the computer and switch off the UPS outputs; it is not a routine connectivity test.

## Troubleshooting

Start with the logs:

```sh
sudo journalctl -b -u nut-driver-enumerator.service -u nut-driver@myups.service -u nut-server.service -u nut-monitor.service --no-pager
```

| Symptom | Check first |
| --- | --- |
| No matching UPS | Correct driver, working data cable and device selectors in `ups.conf`. Compare with `nut-scanner -U`. |
| Permission denied or cannot claim USB device | Another driver may own the device, or its USB permissions may be wrong. The package supplies `/usr/lib/udev/rules.d/62-nut-usbups.rules`; after a fresh installation, reconnect the **USB data cable** to apply device rules. |
| Connection refused | `nut-server.service` is running and `upsd.conf` listens on the address used by `upsc`. |
| Unknown UPS | The name before `@` exactly matches the section name in `ups.conf`. |
| Driver not connected or data stale | Inspect the driver service and journal; a running data server does not establish communication with the UPS. |
| Authentication or access error in `upsmon` | The account, password and `primary` role agree between `upsd.users` and `upsmon.conf`; the files are readable by the `nut` group. |

After changing `ups.conf`, ask the enumerator to apply the change:

```sh
sudo systemctl restart nut-driver-enumerator.service
```

For changes to `upsd.users`, reload `nut-server.service`; for changes to `upsmon.conf`, restart `nut-monitor.service`. Changes to server listening addresses require restarting `nut-server.service`. Recheck the logs and UPS readings after applying changes.

## Further options

**Other computers on the same UPS.** NUT supports one server sharing UPS status with monitors on other computers. This requires explicit network listening, access controls and appropriate monitoring accounts. Follow the [NUT configuration guide](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html) and your distribution's service instructions when extending this local setup.

**A newer driver or a custom build.** Start with [Arch's NUT packaging recipe](https://gitlab.archlinux.org/archlinux/packaging/packages/nut) and the [Arch build system guidance](https://wiki.archlinux.org/title/Arch_build_system), including clean-chroot builds, to produce a package that pacman can track. For controlled testing of upstream drivers, see [NUT's source installation guide](https://github.com/networkupstools/nut/blob/master/INSTALL.nut.adoc). Avoid an unmanaged `make install` over pacman-owned files.

## References

- [Arch Linux NUT package and file list](https://archlinux.org/packages/extra/x86_64/nut/)
- [ArchWiki: Network UPS Tools](https://wiki.archlinux.org/title/Network_UPS_Tools)
- [NUT configuration guide](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html)
- [Driver enumerator manual](https://networkupstools.org/docs/man/nut-driver-enumerator.html)
- [upsmon.conf manual](https://networkupstools.org/docs/man/upsmon.conf.html)

The installed manual pages, such as `man ups.conf`, `man upsd.users` and `man upsmon.conf`, document the version on your system.
