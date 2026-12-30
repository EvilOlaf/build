# Sound and camera files for the ASUS Zenbook A16 (UX3607OA)

The BSP hook `post_family_tweaks_bsp__glymur_sound_camera` in `config/sources/families/glymur.conf` installs these files.

| File | Source | Target |
|---|---|---|
| `GLYMUR-ASUS-Zenbook-A16-UX3607OA-tplg.bin` | Built from `linux-msm/audioreach-topology`, see below | `/lib/firmware/updates/qcom/glymur/` |
| `LICENSE.audioreach-topology` | `LICENSE.BSD-3-Clause` of that repository | same directory |
| `ucm/HiFi.conf` | FixItFoundry/zenbook-a16-linux | `/usr/share/alsa/ucm2/Qualcomm/zenbook-a16/` |
| `ucm/GLYMUR-ASUS-Zenbook-A16-UX3607OA.conf` | FixItFoundry/zenbook-a16-linux | `/usr/share/alsa/ucm2/conf.d/glymur/`, with a link for the DMI long name |
| `51-glymur-ucm.conf` | FixItFoundry/zenbook-a16-linux | `/etc/wireplumber/wireplumber.conf.d/` |
| `52-glymur-camera.conf` | Armbian | `/etc/wireplumber/wireplumber.conf.d/` |

## Why the topology is here

linux-firmware has a topology file for this laptop, but it is a copy of the reference board file.
That file has only the speakers and the internal microphones.
This topology adds the headset and the three DisplayPort outputs. The UCM profile needs them.
The kernel reads `firmware/updates` first, so no file of a firmware package changes.

## Topology build

Source commit: `31eaaac08da364cb346681b132129028b9c583f4`, file `glymur/GLYMUR-ASUS-Zenbook-A16-UX3607OA.m4`.
Tools: `m4` and `alsatplg` 1.2.14 (package `alsa-utils`).

```bash
git clone https://github.com/linux-msm/audioreach-topology.git && cd audioreach-topology
git checkout 31eaaac08da364cb346681b132129028b9c583f4
m4 -I . glymur/GLYMUR-ASUS-Zenbook-A16-UX3607OA.m4 > a16.conf
alsatplg -c a16.conf -o GLYMUR-ASUS-Zenbook-A16-UX3607OA-tplg.bin
```

SHA-256 of the result: `3c3b3abac69fa159713eb9efc119c10540a56e18af5b934fd132e21d242b8af6`

## Limits

- The speakers have no protection. The profile sets fixed amplifier gains.
- Tested on the laptop: speakers and internal microphones through PipeWire.
- Not tested: headset, DisplayPort and HDMI sound.

## When to remove

Remove the topology when linux-firmware has the real file for this laptop.
Remove the UCM files when the `alsa-ucm-conf` package of the release has a profile for this laptop.
