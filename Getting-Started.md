# Getting started with OSPy

This page is the shortest supported path from a prepared Raspberry Pi or Debian machine to a secured OSPy installation. Use the [complete installation guide](Installation) for all package choices, remote-access modes, HTTPS, uninstallation and recovery details.

## Requirements

- Raspberry Pi OS or Debian 12
- Python 3.11 or newer
- SSH or local terminal access with `sudo`
- A supported Raspberry Pi output board or other configured station hardware

## 1. Download and run the installer

```sh
wget https://raw.githubusercontent.com/martinpihrt/OSPy/master/ospy_setup.sh
sudo bash ospy_setup.sh
```

The interactive installer selects optional system components, the installation directory and one remote-access mode. The stable installation channel uses the tested `master` branch.

## 2. Choose how OSPy is reachable

For a first setup, local-network access is the simplest choice. Managed Cloudflare Tunnel, temporary Cloudflare Quick Tunnel, Tailscale Serve, Tailscale Funnel and direct OSPy HTTPS are described with their security implications in [Installation](Installation).

> **Security warning:** Passwordless mode is only for a trusted, isolated LAN. Every device that can reach OSPy has administrator access until a password is configured. Never expose passwordless OSPy to the Internet or an untrusted network.

## 3. Complete the first login

1. Open the local or remote address printed by the installer.
2. Sign in with the generated administrator password unless trusted-LAN passwordless mode was deliberately selected.
3. Open **Options** and change or create the administrator password immediately.
4. Configure the correct number of outputs, stations and master-station behavior for the connected hardware.
5. Create an OSPy backup after the initial configuration.

## 4. Create the first schedule

Open **Programs**, add a program, choose its days or repetition rule, set a start time and assign station durations. The [Programs](Programs) page explains all supported schedule types, calendar filters, program groups, pauses, sunrise/sunset scheduling and one-time postponement.

## 5. Add optional plug-ins

Open **Plugins → Manage → Install New Plugin** and use the official repository. Review compatibility, dependencies, hardware resources and requested permissions before activation. The [plug-in catalog](Plugins) lists every official plug-in with its current version and description.

## 6. Learn daily operation

Choose your language on the [web-interface guide](Web-Interface) page. It covers Home, programs, run-once control, plug-ins, logs, options, users, security, stations, sensors, diagnostics, backup and recovery.

## If something goes wrong

Do not delete `ospy/data`, because it contains configuration and history. Use the recovery procedure in [Installation](Installation) and collect relevant Diagnostics information before opening an [Issue](https://github.com/martinpihrt/OSPy/issues).
