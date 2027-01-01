---
title: "XEarthLayer on macOS"
description: "Install macFUSE, turn it on once, then install XEarthLayer with the installer package, Homebrew or the Apple Silicon tarball."
weight: 25
---

XEarthLayer runs natively on Apple Silicon Macs. It presents scenery to X-Plane through a virtual filesystem, which on macOS is provided by [macFUSE](https://macfuse.io). macFUSE needs to be turned on once in System Settings, after which XEarthLayer installs and runs like any other command-line tool.

## Requirements

- macOS 15.4 or later on an Apple Silicon Mac
- [macFUSE](https://macfuse.io) 5.3.3 or later
- X-Plane 12.4.0 or later

## Installing macFUSE

XEarthLayer mounts its scenery through macFUSE's FSKit backend. There is no kernel extension to approve and nothing to change in Recovery: you install macFUSE and turn it on once in System Settings.

### 1. Install the package

{{< code lang="bash" copy="true" >}}
brew install --cask macfuse
{{< /code >}}

Or download the installer from [macfuse.io](https://macfuse.io) and run it. If you already have macFUSE 5.3.3 or later, keep it.

### 2. Turn on the file system extension

1. Open **System Settings → General → Login Items & Extensions**.
2. Scroll to **Extensions** and click the **ⓘ** next to **File System Extensions**.
3. Turn on **macFUSE (local)**. System Settings may list both **macFUSE** and **macFUSE (local)**. XEarthLayer needs **macFUSE (local)**.

That is all macFUSE needs, unless X-Plane is on an external drive. If the extension is off, the mount fails and the error says so. XEarthLayer checks for macFUSE every time it starts and points back here if it is missing or too old.

{{< callout type="info" >}}
**Coming from XEarthLayer 0.5.0?** You no longer need the kernel extension you approved for it. Steps 1 and 2 are still needed, because approving the kernel extension does not turn on the file system extension.
{{< /callout >}}

### 3. X-Plane on an external drive

If X-Plane, and so its `Custom Scenery` folder where XEarthLayer mounts, is on an external drive under `/Volumes`, two more things are needed. X-Plane on the internal disk needs neither.

**Give `fskitd` Full Disk Access.** The FSKit mount is made by macOS's `fskitd` daemon, which needs Full Disk Access to reach a folder on an external volume. Without it, the mount fails.

1. Open **System Settings → Privacy & Security → Full Disk Access**.
2. Click **+**, press `Cmd+Shift+G` (the file picker hides `/usr/libexec`) and enter `/usr/libexec/fskitd`.
3. Make sure the new **fskitd** entry is switched on, then start XEarthLayer again.

**Turn ownership on for the drive.** `fskitd` only mounts on a folder owned by the user starting XEarthLayer. Drives formatted for sharing between Macs often have ownership turned off ("Ignore ownership on this volume" in the drive's Get Info window), and on such a drive every file belongs to user 99, whatever `ls` shows. XEarthLayer checks this at startup and stops with the command to fix it:

{{< code lang="bash" copy="true" >}}
diskutil info "/Volumes/<drive>" | grep Owners
sudo diskutil enableOwnership "/Volumes/<drive>"
{{< /code >}}

`Owners: Disabled` means ownership is off. A mount folder made while ownership was off keeps user 99 after ownership is turned on, so XEarthLayer recreates its empty mount folder before every mount. That part needs no action.

XEarthLayer installs one of three ways. The installer package needs no terminal, Homebrew keeps it up to date with `brew upgrade`, and the tarball puts the binary wherever you like. Choose one.

## Install with the installer package

Download [{{< download-file "macos_pkg" >}}]({{< download-url "macos_pkg" >}}), double-click it and follow the Installer. It puts `xearthlayer` in `/usr/local/bin`, which is already on your `PATH`, so it runs from any new terminal:

{{< code lang="bash" copy="true" >}}
xearthlayer --version
{{< /code >}}

The package is signed with the project's Developer ID Installer certificate and notarized by Apple, with the ticket stapled to it. It installs without a network connection, and the command runs straight away with no first-run check. The binary inside is the same signed file as the one in the tarball. The installer refuses a Mac older than macOS 15.4.

To update, install the next release's package over it. To remove it:

{{< code lang="bash" copy="true" >}}
sudo rm /usr/local/bin/xearthlayer && sudo pkgutil --forget net.defreyssi.xearthlayer
{{< /code >}}

{{< callout type="info" >}}
Moving to the installer package from Homebrew or the tarball? The old copy, in `/opt/homebrew/bin` or `~/.local/bin`, usually comes first on your `PATH` and keeps answering `xearthlayer`. `which -a xearthlayer` lists every copy. Remove the ones you no longer use: `brew uninstall --cask xearthlayer` for Homebrew, or delete `~/.local/bin/xearthlayer`.
{{< /callout >}}

The package publishing tool has its own installer, `xearthlayer-publish-v<version>-arm64-macos.pkg`, on the same release page.

## Install with Homebrew

{{< code lang="bash" copy="true" >}}
brew install --cask xearthlayer/tap/xearthlayer
{{< /code >}}

That installs the latest stable release, and `brew upgrade` keeps it current. To follow pre-releases (dev, alpha, beta and rc builds) install `xearthlayer/tap/xearthlayer@prerelease` instead. The two casks conflict, so a Mac is on one channel at a time.

The cask depends on the `macfuse` cask. If macFUSE is already installed from its own installer, add `--skip-cask-deps`. Turning on the file system extension, above, still applies.

{{< callout type="info" >}}
Naming the cask in full, `xearthlayer/tap/xearthlayer`, trusts that one cask and nothing else in the tap. Homebrew applies its download quarantine to every cask, which is why XEarthLayer's binaries are signed and notarized.
{{< /callout >}}

The package publishing tool has its own casks, `xearthlayer/tap/xearthlayer-publish` and `xearthlayer/tap/xearthlayer-publish@prerelease`. It does not need macFUSE and installs alongside either XEarthLayer cask.

## Install from the tarball

Each release carries an Apple Silicon tarball. The binary is signed with the project's Apple Developer ID and notarized by Apple, so macOS runs it as downloaded. The first run of a browser download needs a network connection, because a bare executable cannot carry its notarization ticket and Gatekeeper fetches it once.

Safari unpacks the tarball into a folder of the same name. In that case go straight to that folder:

{{< code lang="bash" copy="true" >}}
cd ~/Downloads/$(basename {{< download-file "macos_tarball" >}} .tar.gz)
{{< /code >}}

With any other browser, unpack it first:

{{< code lang="bash" copy="true" >}}
cd ~/Downloads && tar xzf {{< download-file "macos_tarball" >}}
{{< /code >}}

Then, in either case, move the binary onto your path:

{{< code lang="bash" copy="true" >}}
mkdir -p ~/.local/bin && mv xearthlayer ~/.local/bin/ && xearthlayer --version
{{< /code >}}

If `xearthlayer` is not found, `~/.local/bin` is not on your `PATH`. Add `export PATH="$HOME/.local/bin:$PATH"` to `~/.zshrc` and open a new terminal.

## Then

{{< code lang="bash" copy="true" >}}
xearthlayer setup
{{< /code >}}

The setup wizard detects your X-Plane installation, your memory and your storage type, and offers to open the package manager when it finishes. From there, [Getting Started](../getting-started/#initial-setup) is the same on every platform.

## How macOS differs

### Textures go through the kernel page cache

On Linux, XEarthLayer serves generated textures with direct I/O so every read from X-Plane is visible to it. On macOS, direct I/O interacts badly with X-Plane's memory-mapped texture loading and can crash the simulator, so generated textures are served through the normal kernel page cache instead. It is safe and transparent, with one side effect: repeat reads never reach XEarthLayer, so the FUSE read counters on the dashboard count each texture's first read only. Aircraft position comes from X-Plane's Web API on every platform, so prefetching is unaffected.

### Texture encoding stays on the CPU

Apple Silicon has one GPU, shared with X-Plane's Metal renderer. XEarthLayer therefore encodes textures with the ISPC backend by default, which ships prebuilt Apple Silicon kernels. Setting `texture.compressor = gpu` is honoured, but XEarthLayer warns at startup and marks the Encoding line on the dashboard's Status pane with an amber `!`, because encoding would compete with the simulator for the GPU. `texture.compressor = auto` encodes on the CPU on a Mac. The configuration has no `[gpu]` section there, and `xearthlayer config gpu` has no GPU to choose. The setup wizard never selects `gpu` on a Mac.

### The mount's name in Finder

Finder shows a mounted volume's name in place of the folder it is mounted on. XEarthLayer names its volume after the mount point, so the ortho mount appears in Custom Scenery as `zzXEL_ortho`, the same name X-Plane and the terminal see.

### Checking the mount

`xearthlayer diagnostics` has a macFUSE section. It reads the system rather than asking XEarthLayer, so it works while `xearthlayer run` is up in another terminal:

{{< code lang="text" copy="false" >}}
## macFUSE
Version: 5.5.0
MFMount framework: yes
Mounted: FSKit, /Users/you/X-Plane 12/Custom Scenery/zzXEL_ortho
{{< /code >}}

`Version: not installed` or `MFMount framework: no` means macFUSE is missing or older than 5.3.3. `Mounted: no XEarthLayer volume` while XEarthLayer is running means the mount did not happen, and the log says why. The same check by hand is `mount | grep zzXEL_ortho`, whose line should include `fskit`. The flight log also records the volume and the macFUSE version once after mounting, and warns if the volume is missing or not served by FSKit. Include the diagnostics section when you report a macOS problem.

### Stale mount recovery

If XEarthLayer is killed without unmounting (a crash, a force-quit), macFUSE leaves a stale mount behind and the next run would fail with "Device not configured (os error 6)". XEarthLayer detects this at startup and force-unmounts the stale mount point itself. To do it by hand:

{{< code lang="bash" copy="true" >}}
umount "/path/to/X-Plane 12/Custom Scenery/zzXEL_ortho"
{{< /code >}}

### Reading a mount over SSH

macOS applies its privacy controls per responsible process. Over SSH your commands belong to `sshd`, which has no Full Disk Access by default, and a FUSE mount counts as an external volume. The symptom is misleading: the mount succeeds, then reads fail with `Operation not permitted`. XEarthLayer never returns that error itself, so it always comes from the OS.

Either run XEarthLayer from a Terminal on the Mac (Screen Sharing counts), or grant `sshd` Full Disk Access: System Settings → Privacy & Security → Full Disk Access → **+**, press `Cmd+Shift+G`, enter `/usr/sbin/sshd` (on some versions `/usr/libexec/sshd-keygen-wrapper`), then disconnect and reconnect.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `the macFUSE file system extension needs approval` | Turn on **macFUSE (local)** under File System Extensions. See [Installing macFUSE](#installing-macfuse) |
| `MFMount.framework could not be loaded`, or `MFMount.framework has no ...` | macFUSE is older than 5.3.3, or missing. Update it from [macfuse.io](https://macfuse.io) |
| The mount fails with X-Plane on an external drive | Give `/usr/libexec/fskitd` Full Disk Access. See [X-Plane on an external drive](#3-x-plane-on-an-external-drive) |
| `The drive holding Custom Scenery ignores ownership` at startup | Turn ownership on for the drive. See [X-Plane on an external drive](#3-x-plane-on-an-external-drive) |
| The mount fails with `mount(8) returned 69` or `Resource temporarily unavailable (os error 35)` | macFUSE's generic mount failure. The cause is in `fskitd`'s log: `log show --last 5m --predicate 'process == "fskitd"'`. Usually the file system extension is off, or one of the external drive steps is missing |
| Not sure which macFUSE is installed, or whether the volume is mounted | Run `xearthlayer diagnostics`. See [Checking the mount](#checking-the-mount) |
| "Device not configured (os error 6)" on mount | A stale mount from a previous run. Recovered automatically at startup; see [Stale mount recovery](#stale-mount-recovery) |
| macFUSE stops working after a macOS upgrade | Re-run the macFUSE installer and check **macFUSE (local)** is still on under File System Extensions |
| Mount succeeds but reads fail with `Operation not permitted` | You are probably over SSH. See [Reading a mount over SSH](#reading-a-mount-over-ssh) |
