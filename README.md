# Intel GPU driver for DSM (DVA3221 / denverton)

Makes the graphics unit inside Intel CPUs usable on DSM systems of the **denverton** platform, where Synology ships no driver for it. For Xpenology machines running DSM as a DVA3221.

[Tiếng Việt](README.vi.md)

> **Please read before installing.** You use it at your own risk: a driver runs inside the kernel: a fault can hang the NAS. It has run on **one real machine** so far (DSM 7.4.1, Core i5-8500T, UHD 630). Back up important data first, and do not try it during a RAID rebuild or a large copy.

## What it can do
- Lets programs compute on the Intel GPU through `/dev/dri/renderD*`
- Lets [NextSurveillance](https://github.com/tiennguyenanh/NextSurveillance) recognise people, vehicles and pets on the GPU. Measured on the machine above: 108 ms for a picture instead of 184 ms, with about a tenth of the CPU work
- Is installed like any other package and tried with one button
- Takes itself out when something goes wrong (see below)

This is only the driver. An app that wants to use the GPU has to bring Intel's libraries itself (OpenCL, OpenVINO and so on); NextSurveillance does.

## What it cannot do yet
- **No screen output.** The HDMI or DisplayPort socket stays dark; that part was left out on purpose
- **Video transcoding** (Plex, Jellyfin, Synology Photos and others) has not been tested. Do not count on it
- Intel generation 11 and later (Rocket Lake, Alder Lake, N100…) does not work
- Intel Arc and other graphics cards do not work
- Other platforms than denverton do not work

## What it fits

| | |
|---|---|
| DSM | 7.2, 7.3 and 7.4, kernel 4.4.302+ |
| Platform | denverton (DVA3221) |
| CPU | Intel generations 5 to 10 with a graphics unit: Broadwell, Skylake, Kaby Lake, Coffee Lake, Comet Lake, and Apollo Lake, Gemini Lake. Switched on in the BIOS (Internal Graphics) |
| Not needed on | Synology models whose DSM already has the driver, such as DS920+, DS423+, DS224+ |
| Not possible on | A genuine DVA3221: its CPU has no graphics unit |

How far each version was tested:

| DSM | Compiled | Virtual machine, with forced faults | Real GPU |
|---|---|---|---|
| 7.4 | yes | yes | yes, one machine |
| 7.2 | yes | yes | no |
| 7.3 | yes | no | no |

On the real machine (DSM 7.4.1) the package was installed, all four parts of the GPU passed their check, and the driver loaded by itself after a restart of the NAS. The forced faults were tried in virtual machines only.

## Install
No SSH and no commands.

1. Download `IntelGPUDriver-denverton-….spk` from [Releases](https://github.com/tiennguyenanh/dsm-intel-gpu/releases)
2. DSM → **Package Center** → **Manual Install** → choose the file
3. Open **Intel GPU Driver** from the main menu and press **Try the driver**
4. After about a minute it says that the GPU works. Look around in DSM, then press **All fine, keep it**

Done. From now on the driver is loaded by itself, about 2 minutes after the NAS has started.

![The page of the package](images/page.png)

To turn it off, press **Turn off** on the same page. To remove it, uninstall the package. When an app is still using the GPU, the driver is gone after the next restart.

## When something goes wrong
You need not do anything:

- The driver reports an error: it is taken out at once.
- You do not press "keep": it is taken out after 5 minutes.
- The NAS hangs: it restarts by itself, usually within about 2 minutes, and is as it was before.
- After a hang while loading, after two sudden power losses in a row and after a DSM update, the driver switches itself off. The page tells you why and offers to try again.

If it still hangs after 5 minutes, switch the NAS off with the power button and on again. If you cannot get into DSM, add `gpu_intel=off` to the kernel command line of your loader.

Please open an issue with the text under **Details for a problem report**, also when it works: say which CPU and DSM version you have.

## Root rights
Loading a driver needs root, and DSM 7 runs packages without it. One small program in this package therefore runs as root. It accepts nine fixed words such as "try" and "off", only the package's own account can start it, and the driver is inside it, so that it cannot be swapped. The page is for DSM administrators only.

Synology does not officially offer this way to packages of others. It works on DSM 7.4.1; a later DSM may refuse it.

## Coming soon: NVIDIA driver 550
For DVA3221 systems with an NVIDIA card. It will have its own repository.

**What it is for.** DSM for the DVA3221 comes with NVIDIA driver 440. Newer cards do not work with it, and neither do programs that need a recent CUDA. Driver 550.163.01 is the last branch that still supports DSM's old kernel (4.4).

**What it should bring**
- RTX 30 and RTX 40 cards, which driver 440 does not know, next to the older ones
- A newer CUDA than driver 440 offers, for AI programs and containers
- The base for recognition on NVIDIA cards in NextSurveillance

**Where it stands.** It compiles for DSM 7.2 and 7.3. It has **not been loaded on a machine with a card yet**, so none of this is promised, and there is no download. RTX 50 cards need driver 570 or later, which does not support this kernel.

## For those who prefer SSH
```
sudo sh /usr/local/gpu-intel/gpu.sh try | keep | on | off | log
```

## Licence
GPL-2.0, see `LICENSE`. The driver is built from the kernel sources Synology publishes under the GPL, with changes. `gpu_test` and `gpu-helper` include the GNU C library (LGPL-2.1).

**Source code:** for at least three years from each release, anybody who asks gets the complete source code of these files, at no more than the cost of sending it. Open an issue to ask.

There is no warranty. Not affiliated with Synology Inc., Intel or NVIDIA.
