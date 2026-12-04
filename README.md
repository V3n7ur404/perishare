# PeriShare

Share peripherals between two computers over the local network, with two
features:

1. **Keyboard and mouse (software KVM)**: use one computer's keyboard and mouse
   to control the other, switching with a hotkey (default: `Ctrl+Alt+End`).
2. **Audio / headphones**: the sound of one computer is streamed over the
   network and played on the headphones connected to the other.

Works on **Linux** (focus on **Arch Linux**, on X11 **and Wayland/Hyprland**
through an evdev backend) and **Windows 10/11**. The two machines can be any
combination of operating systems and desktop environments (Arch ⇄ Arch,
Arch ⇄ Windows, Hyprland ⇄ Qtile, etc.).

```
   DESKTOP (server/sender)                   LAPTOP (client/receiver)
  ┌──────────────────────────┐             ┌──────────────────────────┐
  │ physical keyboard + mouse│───input───▶ │ cursor/keys injected     │
  │ system sound             │───audio───▶ │ headphones               │
  │ perishare input-server   │    LAN      │ perishare input-client   │
  │ perishare audio-send     │             │ perishare audio-recv     │
  └──────────────────────────┘             └──────────────────────────┘
```

The roles are independent: any machine can be an input server and/or an audio
sender. Traffic is authenticated with a shared secret (HMAC-SHA256) and
encrypted with AES-256-GCM. Typed keys include passwords, so do not disable
encryption without a good reason.

## Installation

Common requirement: **Python 3.11 or newer**.

### Arch Linux

Option A: native package (recommended):

```bash
# AUR dependencies (makepkg does NOT resolve them by itself, so install them first).
# python-evdev, python-cryptography and tk come from the official repositories.
yay -S python-pynput python-sounddevice
git clone https://github.com/V3n7ur404/perishare.git
cd perishare/packaging/arch
makepkg -si
```

> If you see `target not found: python-sounddevice` (or `python-pynput`), it is
> because those two dependencies are in the AUR and `makepkg -si` only resolves
> the ones in the official repositories. Install them first with
> `yay -S python-pynput python-sounddevice` (or another AUR helper) and run
> `makepkg -si` again.

Option B: pipx (pulls the Python dependencies from PyPI, no AUR needed):

```bash
sudo pacman -S python-pipx tk portaudio
git clone https://github.com/V3n7ur404/perishare.git
pipx install ./perishare
```

> **Wayland / Hyprland:** the keyboard/mouse feature has two backends. The
> default (`pynput`) works on X11 and Windows. On **Wayland (Hyprland, Sway,
> GNOME/KDE Wayland)** the app automatically uses the **`evdev`** backend,
> which works at kernel level and runs under any compositor. It needs a
> one-time permissions setup. See
> [Input backend and Wayland](#input-backend-and-wayland) below. The audio
> feature works in any session with no extra setup.

### Windows 10 / 11

1. Install [Python 3.11+](https://www.python.org/downloads/) and check
   **"Add python.exe to PATH"**. Reopen PowerShell afterwards.
2. **Download the code** to this machine. Without Git set up, the easiest way
   is the ZIP: on the repository page, click the green **Code → Download ZIP**
   button and extract it (for example to `C:\Users\<you>\perishare`). With Git:
   `git clone <url>`.
3. **Enter the project folder** in PowerShell and run the installer. The path
   `packaging\windows\install.ps1` is relative to the current folder. If you
   are not inside the project, you get a "file does not exist" error:

```powershell
cd C:\Users\<you>\perishare            # the folder where you extracted/cloned
dir packaging\windows\install.ps1      # confirm the file shows up
powershell -ExecutionPolicy Bypass -File packaging\windows\install.ps1
```

The script creates an isolated environment in `%LOCALAPPDATA%\perishare` and a
`perishare.cmd` shortcut. When Windows asks, **allow Python through the
firewall on private networks** (needed only on the machine acting as
server/sender).

## Configuration

On the first machine:

```bash
perishare init
```

This creates `config.toml` (Linux: `~/.config/perishare/`, Windows:
`%APPDATA%\perishare\`) with a random secret. **Copy that same file to the
other machine**, because the `secret` field must be identical on both. On the
client/receiver machine, set `server_host` to the other machine's IP (find it
with `ip addr` on Linux or `ipconfig` on Windows).

See all the commented options in [`config.example.toml`](config.example.toml).

## Usage

### Feature 1: keyboard and mouse

On the machine with the physical peripherals (for example the desktop):

```bash
perishare input-server
```

On the machine to be controlled (for example the laptop):

```bash
perishare input-client
```

On the **server machine's keyboard** (where the capture happens), press
**`Ctrl+Alt+End`** (configurable in `toggle_hotkey`) to send the
keyboard/mouse to the remote machine, and press it again to come back. The
hotkey is detected only on the server, so pressing it on the client does
nothing. If the connection drops, control returns to the local machine
automatically and any keys held down are released on the remote one.

> Avoid `Ctrl+Alt+F1`…`F12` as the hotkey: on Linux they are reserved for
> switching virtual terminals (TTY), and the kernel/X11 may intercept them
> before the app sees them. With the `evdev` backend on the server, the hotkey
> is read straight from the kernel, which is more reliable than `pynput` on X11.

### Input backend and Wayland

The keyboard/mouse feature has two backends, chosen by `backend` in `[input]`
(default `"auto"`):

| Backend | Where it works | Permissions |
|---|---|---|
| `pynput` | X11 and Windows 10/11 | none |
| `evdev` | **Linux at kernel level**: Wayland (Hyprland/Sway/GNOME/KDE), X11 and console | `input` group + udev rule |

With `"auto"`: Windows and Linux/X11 use `pynput`, and Linux/Wayland uses
`evdev`. So in the **Arch Hyprland ⇄ Arch Qtile** case everything works: the
Hyprland side uses `evdev` and the Qtile side can use either one.

**Enabling the evdev backend (once per machine):**

```bash
perishare input-devices                  # diagnostics: devices and permissions
./packaging/linux/setup-permissions.sh   # interactive script, asks for confirmation
```

The script asks before every step and never overwrites anything without
confirmation. If you prefer to do it manually:

```bash
sudo usermod -aG input $USER         # and log in again
sudo cp packaging/linux/99-perishare-uinput.rules /etc/udev/rules.d/
sudo cp packaging/linux/perishare-uinput.conf     /etc/modules-load.d/
sudo modprobe uinput
sudo udevadm control --reload-rules && sudo udevadm trigger
```

(When you install from the Arch package, the udev rule and the module come
with it. You only need to join the `input` group.)

**evdev backend safety.** To suppress local input in remote mode, `evdev`
captures the keyboard/mouse exclusively (a *grab*). This comes with several
safeguards so you never get "locked out":

- the *grab* only happens in **remote mode**; in local mode the machine is
  yours;
- the **toggle hotkey** is read straight from the kernel and always releases
  control, even with the *grab* active;
- **any** exit (hotkey, `Ctrl+C`, `stop`, `SIGTERM`, connection drop) releases
  the *grab*, and if the process dies the kernel releases it by itself, so you
  cannot be stuck with the program gone;
- if you want zero risk, use `grab = false`: input goes to both machines at the
  same time (the local one is not suppressed).

The virtual injection device (client side) does not interfere with your
physical keyboard. Fidelity is highest between Linux ⇄ Linux (it sends the
kernel key code). For Windows/X11 there is a US layout map for letters and
symbols.

### Feature 2: audio / headphones

First pick the devices with:

```bash
perishare devices
```

On the machine whose sound should be streamed, set `capture_device` to a
device that captures the **system sound**:

- **Linux (PipeWire/PulseAudio):** a device with `monitor` in the name, for
  example `capture_device = "monitor"`;
- **Windows:** enable **Stereo Mix** (Sound panel → Recording) or use a virtual
  cable such as [VB-Audio Cable](https://vb-audio.com/Cable/), and point
  `capture_device` at it.

Then:

```bash
# on the machine that sends the sound
perishare audio-send

# on the machine with the headphones
perishare audio-recv
```

Tip: if you select a **microphone** in `capture_device`, the same pair of
commands streams the microphone instead of the system sound.

### Graphical panel

```bash
perishare gui
```

Opens a window with start/stop buttons for the four services and the live log.
(On Arch it needs the `tk` package.)

### Start automatically (Arch / systemd)

The package installs user units for the "secondary machine" roles:

```bash
systemctl --user enable --now perishare-input-client
systemctl --user enable --now perishare-audio-recv
```

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Authentication failure | The `secret` differs between machines. Copy the same `config.toml`. |
| Input does not work on Wayland | Enable the evdev backend: `perishare input-devices` and `./packaging/linux/setup-permissions.sh` (`input` group + udev rule). |
| `No permission for ... /dev/uinput` | Install the udev rule and join the `input` group. Run `perishare input-devices` to diagnose. |
| No keyboard/mouse found | Join the `input` group (`sudo usermod -aG input $USER`) and log in again. |
| Choppy audio | Increase `blocksize` (for example 960) in the config of both machines. |
| Server unavailable | Check `server_host`, whether the service is running on the other machine, and the firewall (ports 42800/42801 TCP). |
| Hotkey does not toggle | A key in the hotkey may be taken by the system. Change `toggle_hotkey` (for example `<ctrl>+<alt>+<f9>`). |
| Afraid of "locking" the keyboard (evdev) | The hotkey and the end of the process always release the *grab*. Or use `grab = false` to never capture exclusively. |
| Wrong accent/symbol between Linux and Windows | The cross-platform map is US. Between Linux ⇄ Linux (evdev) fidelity is complete through the kernel key code. |
| Bluetooth peripheral reconnected and stopped working | `input-server` opens the devices at startup. If a keyboard/mouse (BT or USB) drops and comes back, restart `input-server` to capture the new node. |
| Bluetooth headphones with audio delay | A2DP latency adds to the network latency. Increase `blocksize` if it stutters. The microphone on BT headsets (HSP/HFP) has low quality, but you normally capture the system sound, not the mic. |

## Bluetooth

It works: the app operates at the system device level, so **Bluetooth
keyboards, mice and headphones are treated like any other**, as long as they
are already paired and connected by the OS itself (the app does not do the
pairing).

- **Keyboard/mouse (feature 1):** a BT device shows up as a normal
  `/dev/input/event*` (Linux) or HID (Windows). The evdev or pynput backend
  captures it like a USB one, including the *grab*.
- **Headphones (feature 2):** point `playback_device` at the BT headphones (or
  leave it empty if they are already the default output). Bluetooth (A2DP)
  latency adds to the network latency. That is fine for listening to system
  sound and less ideal for tight synchronization.
- **Hot-plug limitation:** input devices are opened when `input-server` starts.
  If a BT peripheral disconnects and reconnects in the middle of a session,
  restart the service (the same goes for a USB reconnection).

## Development

```bash
python -m unittest discover -s tests -v   # tests (protocol, security, config)
pip install -e .                          # editable install
```

Architecture in short: length-prefixed TCP messages (`perishare/netmsg.py`);
HMAC + AES-256-GCM handshake (`perishare/security.py`); input with two backends
selected in `perishare/inputshare/backends.py`: `pynput` (X11/Windows, in
`server.py`/`client.py`) and kernel-level `evdev`/uinput (`evdev_server.py`/
`evdev_client.py`), with the shared transport in `transport.py` and key
translation in `keymap.py`; audio capture/playback with sounddevice/PortAudio,
PCM s16le and a jitter buffer (`perishare/audioshare/`).

## License

[MIT](LICENSE)
