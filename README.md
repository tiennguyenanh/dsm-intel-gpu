# Intel GPU driver for DSM (DVA3221 / denverton) — test release

Makes the graphics unit inside Intel CPUs usable on DSM systems of the **denverton** platform, where Synology ships no driver for it. For Xpenology machines running DSM as a DVA3221.

[Tiếng Việt](README.vi.md)

> **This is a test release, at your own risk.** A driver runs inside the kernel: a fault can hang the NAS. It has run on **one real machine** so far (DSM 7.4.1, Core i5-8500T, UHD 630). Back up important data first, and do not try it during a RAID rebuild or a large copy.

## What it can do
- Lets programs compute on the Intel GPU through `/dev/dri/renderD*`
- Lets [NextSurveillance](https://github.com/tiennguyenanh/NextSurveillance) recognise people, vehicles and pets on the GPU. Measured on the machine above: 108 ms for a picture instead of 184 ms, with about a tenth of the CPU work
- Can be tried without installing anything: a restart of the NAS removes it
- Takes itself out when something goes wrong (see below)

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

## Use
Download the archive from Releases and unpack it in a shared folder on `/volume1`. Connect by SSH, go to that folder, then:

```
sudo sh gpu.sh try        load it and test the GPU; installs nothing
sudo sh gpu.sh keep       within 5 minutes, when the NAS is fine
sudo sh gpu.sh enable     load it at every start; possible after "keep"
sudo sh gpu.sh disable    no longer load it at start
sudo sh gpu.sh status     state and log
sudo sh gpu.sh remove     take it out and delete everything
```

## When something goes wrong
- The driver reports an error: it is taken out at once.
- You do not run `keep`: it is taken out after 5 minutes.
- The NAS hangs: it restarts by itself, usually within about 2 minutes, and is as it was before.
- It still hangs after 5 minutes: switch it off with the power button and on again. The driver is not loaded.
- With `enable`, loading at start is switched off by itself after a hang while loading, after two sudden power losses in a row, and after a DSM update.
- You cannot get into DSM: add `gpu_intel=off` to the kernel command line of your loader.

Please open an issue with `state/log.txt`, also when it works: say which CPU and DSM version you have.

## Coming soon: NVIDIA driver 550
For DVA3221 systems with an NVIDIA card. It will have its own repository.

**What it is for.** DSM for the DVA3221 comes with NVIDIA driver 440. Newer cards do not work with it, and neither do programs that need a recent CUDA. Driver 550.163.01 is the last branch that still supports DSM's old kernel (4.4).

**What it should bring**
- RTX 30 and RTX 40 cards, which driver 440 does not know, next to the older ones
- CUDA up to 12.4, for AI programs and containers
- The base for recognition on NVIDIA cards in NextSurveillance

**Where it stands.** It compiles for DSM 7.2 and 7.3. It has **not been loaded on a machine with a card yet**, so none of this is promised, and there is no download. RTX 50 cards need driver 570 or later, which does not support this kernel.

## Licence
GPL-2.0, see `LICENSE`. The driver is built from the kernel sources Synology publishes under the GPL, with changes. `gpu_test` includes the GNU C library (LGPL-2.1).

**Source code:** for at least three years from each release, anybody who asks gets the complete source code of these files, at no more than the cost of sending it. Open an issue to ask.

There is no warranty. Not affiliated with Synology Inc., Intel or NVIDIA.
