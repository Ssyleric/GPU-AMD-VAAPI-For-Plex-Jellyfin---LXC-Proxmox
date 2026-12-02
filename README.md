# AMD GPU (VAAPI) for Plex & Jellyfin in Proxmox LXC

This document describes the configuration of the RX 6700 XT for **Plex** (CT `20232400`) and **Jellyfin** (CT `20308096`) under **Proxmox VE 8**, in **unprivileged** LXC containers, with **VAAPI** hardware transcoding.

---

## 1. Context

- **Proxmox host**

  - Kernel: `6.8.12-16-pve`
  - GPU: **AMD Radeon RX 6700 XT (Navi 22)**, `amdgpu` driver
  - Devices exposed on the host:
    ```bash
    ls -l /dev/dri
    # card0 -> AMD GPU
    # renderD128 -> render node (VAAPI, ROCm, etc.)
    ```
- **Containers concerned**

  - Plex: CT **`20232400`**, hostname `plex`
  - Jellyfin: CT **`20308096`**, hostname `jellyfin`
  - Both are **unprivileged** LXCs created through the **community-scripts** (Helper-Scripts).

Objective:

> Give access to the GPU through **/dev/dri** in the two LXCs and enable the VAAPI hardware transcoding in Plex & Jellyfin.

---

## 2. LXC configuration on the Proxmox side

### 2.1 Plex (CT 20232400): `/etc/pve/lxc/20232400.conf`

**Final** configuration (important part):

```ini
# Plex LXC (Helper-Scripts)
arch: amd64
cmode: shell
cores: 12
features: keyctl=1,nesting=1
hostname: plex
memory: 4096
mp0: /mnt/pve/movie,mp=/movie
mp1: /mnt/pve/music,mp=/music
mp2: /mnt/pve/anime,mp=/anime
mp3: /mnt/pve/serie,mp=/serie
nameserver: 192.168.20.1
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:2C:BF:A3,ip=192.168.20.202/24,type=veth
onboot: 1
ostype: ubuntu
rootfs: vm-docker:vm-20232400-disk-0,size=300G
searchdomain: z-server.me
startup: order=4
swap: 2048
tags: community-script;linux;lxc;marechal;media;server;share;ssh;webserver

# 🔹 Access to the GPU through /dev/dri
lxc.cgroup2.devices.allow: c 226:* rwm
lxc.mount.entry: /dev/dri dev/dri none bind,optional,create=dir
```

> ⚠️ Important:
> **NO** `dev0:` or `dev1:` line must be present.
> The **complete bind-mount of `/dev/dri`** through `lxc.mount.entry` + the `c 226:*` rule are enough.

After modification:

```bash
pct stop 20232400
pct start 20232400
```

---

### 2.2 Jellyfin (CT 20308096): `/etc/pve/lxc/20308096.conf`

**Final** configuration (important part):

```ini
# Jellyfin LXC (Helper-Scripts)
arch: amd64
cmode: shell
cores: 12
features: keyctl=1,nesting=1
hostname: jellyfin
memory: 6144
mp0: /mnt/pve/movie,mp=/movie
mp1: /mnt/pve/music,mp=/music
mp2: /mnt/pve/anime,mp=/anime
mp3: /mnt/pve/serie,mp=/serie
nameserver: 192.168.20.1
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:E7:9C:CC,ip=192.168.20.203/24,type=veth
onboot: 1
ostype: ubuntu
rootfs: vm-docker:vm-20308096-disk-0,size=100G
searchdomain: z-server.me
startup: order=5
swap: 2048
tags: community-script;linux;lxc;marechal;media;server;share;ssh;webserver

# 🔹 Access to the GPU through /dev/dri
lxc.cgroup2.devices.allow: c 226:* rwm
lxc.mount.entry: /dev/dri dev/dri none bind,optional,create=dir
```

Restart:

```bash
pct stop 20308096
pct start 20308096
```

---

## 3. Checks in the containers

### 3.1 Plex: GPU devices visible in the LXC

On the **host**:

```bash
pct stop 20232400
pct start 20232400
pct console 20232400
# (Ctrl+a q to quit the console)
```

In the Plex container:

```bash
ls -l /dev/dri
```

We should see something like:

```text
crw-rw---- 1 root video  226,   0 ... card0
crw-rw---- 1 root render 226, 128 ... renderD128
```

### 3.2 Jellyfin: visible GPU devices

On the host:

```bash
pct stop 20308096
pct start 20308096
pct console 20308096
```

In the Jellyfin container:

```bash
ls -l /dev/dri
```

Similar expected output with `card0` and `renderD128`.

---

## 4. `video` / `render` groups for Plex & Jellyfin

The applications must run with a user member of the `video` and `render` groups.

### 4.1 Plex

In the Plex container:

```bash
grep -w 'video\|render' /etc/group
```

You had:

```text
video:x:44:plex
render:x:118:
```

We therefore add `plex` in `render`:

```bash
usermod -aG video,render plex
id plex
```

Check that the output indeed contains `video` and `render`.

Restart Plex:

```bash
systemctl restart plexmediaserver 2>/dev/null || systemctl restart plex 2>/dev/null
```

---

### 4.2 Jellyfin

In the Jellyfin container:

```bash
grep -w 'video\|render' /etc/group
```

You had:

```text
video:x:44:jellyfin
render:x:104:jellyfin
```

So `jellyfin` is already in the right groups.
If needed:

```bash
usermod -aG video,render jellyfin
id jellyfin
systemctl restart jellyfin
```

---

## 5. VAAPI validation with `vainfo`

You can quickly test the VAAPI support in one of the containers (Plex or Jellyfin).

Installation (Plex example, Ubuntu 22.04):

```bash
apt update
apt install -y vainfo mesa-va-drivers
vainfo
```

Example of output (summary):

```text
libva info: VA-API version 1.14.0
libva info: Trying to open /usr/lib/x86_64-linux-gnu/dri/radeonsi_drv_video.so
libva info: va_openDriver() returns 0
vainfo: VA-API version: 1.14 (libva 2.12.0)
vainfo: Driver version: Mesa Gallium driver ... for AMD Radeon RX 6700 XT
...
VAProfileH264Main               : VAEntrypointVLD
VAProfileH264Main               : VAEntrypointEncSlice
VAProfileHEVCMain               : VAEntrypointVLD
VAProfileHEVCMain10             : VAEntrypointVLD
VAProfileHEVCMain10             : VAEntrypointEncSlice
...
```

The lines `VAProfile...` / `VAEntrypointEncSlice` confirm that the hardware encoding is available.

---

## 6. Configuration in Plex

In the Plex web interface:

1. Go to: **Settings → Server → Transcoder**
2. Enable:
   - ✅ **Use hardware acceleration when available**
3. Keep the **automatic / VAAPI** mode (Plex will use `/dev/dri`).

To force a transcoding:

- Play a 4K movie (or at least 1080p)
- On the client, reduce the quality (e.g. 720p 4 Mbps) to force the transcoding.

Optional: check in the Plex playback stats that the codec shows the mention "(hw)" or that the transcode uses VAAPI.

---

## 7. Configuration in Jellyfin

In the Jellyfin interface:

1. Go to: **Dashboard → Playback → Transcoding**
2. **Hardware acceleration** section:
   - Choose **VAAPI**
   - Device: `/dev/dri/renderD128` (or leave Automatic if Jellyfin detects it)
3. Check:
   - Hardware decoding
   - Hardware encoding (si proposé)
4. Save.

To test:

- Play a 4K or high-quality 1080p video.
- Lower the resolution / the bitrate on the client side to force the transcoding.
- Check in **Dashboard → Active sessions** that the codec uses VAAPI.

---

## 8. GPU 4K stress-test with `ffmpeg`

To **push the RX 6700 XT into the red**, you can use a 4K test file in the Plex (or Jellyfin) LXC and transcode through VAAPI.

### 8.1 Example of 4K test file (in Plex)

In the Plex container:

```bash
cd /movie
mkdir -p test4k
cd test4k

# Example: 4K file downloaded manually (4K demo, test movie, etc.)
# wget "https://.../mon_fichier_4k.mp4" -O 4k-test.mp4
```

> Replace the URL with a real 4K file (test movie, 4K demo, etc.)
> The important point: resolution 3840x2160 and high bitrate to properly load the GPU.

### 8.2 Transcoding 4K → H.264 through VAAPI

Still in the Plex LXC, in `/movie/test4k`:

```bash
ffmpeg -hwaccel vaapi -vaapi_device /dev/dri/renderD128 \
  -i 4k-test.mp4 \
  -vf 'format=nv12,hwupload' \
  -c:v h264_vaapi -b:v 20M \
  -f null -
```

Explanations:

- `-hwaccel vaapi -vaapi_device /dev/dri/renderD128`: hardware decoding through VAAPI.
- `format=nv12,hwupload`: format suited to the VAAPI pipeline.
- `-c:v h264_vaapi`: H.264 encoding on the GPU.
- `-f null -`: the video output is not written to disk (pure GPU load).

You can run **several ffmpeg in parallel** (two shells) for even more load.

---

## 9. Monitoring of the GPU load on the host

On the **Proxmox host**, during a transcoding (Plex, Jellyfin or ffmpeg), you can monitor the load of the RX 6700 XT.

Installation of `radeontop` (if not already done):

```bash
apt update
apt install -y radeontop
radeontop
```

Otherwise, simple text method (depending on what the kernel exposes):

```bash
watch -n1 "cat /sys/kernel/debug/dri/0/amdgpu_pm_info | egrep 'GPU load|GPU freq|Memory freq' || echo 'no debug info'"
```

You should see the GPU load increase as soon as:

- a Plex transcoding is running,
- a Jellyfin transcoding is running,
- or a VAAPI `ffmpeg` is running in an LXC.

---

## 10. Quick summary

- The **AMD GPU** is exposed in the LXCs through:
  - `lxc.cgroup2.devices.allow: c 226:* rwm`
  - `lxc.mount.entry: /dev/dri dev/dri none bind,optional,create=dir`
- No `dev0:` / `dev1:` in the LXC confs: not needed, and it breaks `autodev`.
- The users `plex` and `jellyfin` are in the groups:
  - `video`
  - `render`
- Plex & Jellyfin are configured in **VAAPI**.
- The 4K tests + `ffmpeg` confirm that the RX 6700 XT is indeed used.

This README is the reference for the GPU/VAAPI configuration of Plex & Jellyfin on this Proxmox cluster.
