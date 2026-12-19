# SnugButler

Put the channels you watch into one list, even if they come from different IPTV providers. The same channel appears once in your lineup, even if several providers carry it. Arrange your favourites once and use the same list in your browser and in compatible TV players. In the browser, you can see what’s on across your providers, watch live TV, and schedule one-off or recurring recordings.

If two providers carry the same channel, choose which one SnugButler tries first. If that source is unavailable, SnugButler can try the other without moving the channel in your list. You can also use a second programme guide to fill gaps in the first.

SnugButler runs on your own hardware and works with your existing IPTV accounts and playlists. On supported hardware, experimental [commercial detection](#commercial-detection) can mark ad breaks in recordings.

![SnugButler programme guide with four channels and three scheduled programmes](screenshots/programme-guide.png)

<details>
<summary>Planned recordings</summary>

![SnugButler showing three planned recordings](screenshots/planned-recordings.png)

</details>

## Quick start

### Standalone executable

Download the executable for your operating system and CPU from [GitHub Releases](https://github.com/dlueth/snugbutler/releases). Each release provides a `SHA256SUMS` file for verification.

Run the executable from a terminal. This example uses Linux x86-64. Replace the filename for other builds, such as `snugbutler.darwin.arm64` on Apple Silicon.

```sh
chmod +x ./snugbutler.linux.amd64
./snugbutler.linux.amd64 -storage ./storage
```

On Windows, open PowerShell in the download folder and run `.\snugbutler.windows.amd64.exe -storage .\storage` on x86-64 or `.\snugbutler.windows.arm64.exe -storage .\storage` on ARM64.

### Docker on Linux

The `:latest` image supports Linux x86-64, ARM64, ARMv6 and ARMv7. The host network lets compatible TV clients discover SnugButler on the LAN. The bind mount keeps your settings and recordings when you replace the container.

```sh
mkdir -p storage
docker run -d --name snugbutler --restart unless-stopped --pull always \
  --network host --user "$(id -u):$(id -g)" \
  --mount type=bind,source="$(pwd)/storage",target=/storage \
  ghcr.io/dlueth/snugbutler:latest
```

## Set up your first playlist

Open [http://localhost:49494](http://localhost:49494). From another device on your network, use the server's LAN address and port `49494`.

1. Under **Configuration → IPTV**, add your TV source and enter its credentials if required. Supported sources include Zattoo (including 1&1 TV, WWZ Blizz TV, SAK TV, senseLAN NexTV and wambo TV), Teleboy, waipu.tv, blue TV, M3U and Xtream. For a network tuner, follow [DVB and SAT>IP](#dvb-and-satip). Channel availability depends on your source and subscription.
2. Under **Configuration → EPG**, add and enable a programme guide source. If you have more than one, order them by preference. Confirm the channel matches under **Assignments**.
3. Under **Configuration → Playlists**, create a playlist, add channels and enable at least one playlist user. Enable the interfaces you want to use in the playlist settings.

For a client with specific playback limits, create a profile under
**Configuration → Profiles** and assign it to the playlist user under
**Configuration → Playlists → Users**. The default **Passthrough** profile
keeps the original stream. Profile changes apply the next time playback starts
and existing playlist links stay valid.

In the updated profile editor, choose **Passthrough** or **Custom** separately
for picture and audio. Drag quality, language and audio format tags to set their
priority. The profile also lets you exclude audio description. If you used the
previous installation-wide track preferences under **Settings**, recreate them
in a profile and assign it to the relevant playlist users.

Open **Usage** to see active playback and recordings, including which source
and playback profile each stream uses. Select a measurement point to inspect
video and audio tracks, throughput and interruptions. Measurements are kept
for 24 hours. Sessions and interruptions are kept for seven days.

Keep the service on a trusted network. To protect the web interface from first
startup, set both `SNUGBUTLER_USER` and `SNUGBUTLER_PASSWORD` in the process
or container environment. In Docker, pass `-e SNUGBUTLER_USER -e SNUGBUTLER_PASSWORD`
before the image name to forward those variables from your shell. Web credentials
saved under **Settings** take precedence. Playlist users manage media access
separately, and XMLTV guides are public on the HTTP port.

### DVB and SAT>IP

SnugButler plays free-to-air channels and channels delivered as a clear stream by a SAT>IP receiver or server.

1. Under **Configuration → DVB → Networks**, add a reception network for your delivery system.
2. Under **Inputs**, discover your SAT>IP receiver or add its device description URL. Assign a compatible tuner to the network.
3. Add a start frequency under **Scan**, or choose **Use template** in the satellite network settings. Start a scan. The network appears as a TV source under **Configuration → IPTV** and its channels can be added to a playlist.

Enable **Discover frequencies from network information tables (NIT)** in the scan settings to follow additional frequencies advertised by the broadcaster.

### Connect a TV player or media server

SnugButler serves M3U playlists with XMLTV guide data and supports Xtream players. It can act as a TVHeadend-compatible backend (HTSP and HTTP), a Jellyfin-compatible TV backend, or a virtual HDHomeRun tuner for Plex Media Server.

For playlist-based playback, use VLC with the M3U link, or use M3U and XMLTV in Sparkle TV or Kodi with IPTV Simple Client. Sparkle TV also supports Xtream.

In **Configuration → Playlists**, open **Users** to copy a saved user's personal
**M3U** or **Plex** URL. Copy the XMLTV guide link or the shared **Xtream URL** from
**Playlist settings**. Enter the playlist user's username and password separately
in an Xtream player. To add the virtual tuner in Plex Web, use the copied Plex URL
with its credentials under **Settings → Live TV & DVR**.

Tested HTSP clients include Kodi with the TVHeadend PVR add-on, Fluxceiver and
Sparkle TV. Each enabled HTSP interface has its own port. SnugButler suggests
a free port starting at `29982`.

Moonfin 3.1.1 was tested on macOS through the Jellyfin-compatible interface. Use
LAN discovery or copy the **Jellyfin URL** from **Playlist settings**, then sign
in as a playlist user.

## Recordings and on-demand media

Open a programme in the **Programme guide** to watch it live, schedule a one-time
recording or, when series information is available, set up a series rule.
Manage recordings, timers and rules under **Recordings**. In the web interface,
you can save to the global recording area, a playlist's shared area or a
playlist user's personal area.

Browse and play Zattoo cloud recordings under **Recordings → Sources**, or
synchronize them to keep a local copy. When a source provides on-demand titles,
you can browse them in the **Library** and save available titles locally.

In supported browsers, choose **Picture-in-Picture** in the web player to keep
watching while you browse SnugButler in the same tab. Closing the floating
window restores the player on the current page. Use HTTPS when accessing
SnugButler over your network.

## Back up or move an installation

Keep `storage` when updating. For a full backup, stop SnugButler and copy the
storage directory and any recording directory configured separately with
`-recordings`.

To move to a fresh installation, export an encrypted `.snugmove` file under
**Configuration → Import/Export**. The current v4 format includes settings,
credentials, playlists, recording metadata, timers and rules. Copy the
recording files and their sidecars separately, preserving their directory
structure. Stop the old service before starting the destination with a fresh
`-storage` directory and `-recordings` pointing to the existing or copied
recording directory. In **Import/Export** on the destination, select the file,
enter its passphrase, choose **Preview import** and review it before applying.
Use a source release that can export your installation in the current format.

## GStreamer web playback

From version 0.6.0, the `:gpu` image includes the GStreamer companion for
live and on-demand web playback. It can convert MPEG-2 video and deinterlace
supported H.264 and HEVC streams automatically. It uses hardware
acceleration when the container can access a supported device.

### Set up GStreamer for a standalone download

Standalone SnugButler plays compatible streams directly. For conversion,
install the optional `snugbutler-gstreamer` helper and a GStreamer runtime on
the same host. Add `-gstreamer /absolute/path/to/snugbutler-gstreamer` to its
launch command, or set `SNUGBUTLER_PLAYBACK_GSTREAMER` to that path. If your
helper comes with a `gstreamer-1.0/` plugin directory, keep it beside the helper.

On Ubuntu 26.04 LTS, install the runtime packages from Ubuntu's repositories.
The Ugly plugin set supplies the software MPEG-2 video decoder.

```sh
sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
```

On macOS, install the complete `gstreamer-1.0-<version>-universal.pkg` runtime
from [GStreamer Downloads](https://gstreamer.freedesktop.org/download/#macos).
Use the native SnugButler executable and helper for your Mac's architecture.

To build the helper, extract the GPU source archive from the
[same release](https://github.com/dlueth/snugbutler/releases) as your SnugButler
executable. On Ubuntu 26.04, install the build dependencies.

```sh
sudo apt install build-essential pkg-config libgstreamer-plugins-base1.0-dev \
  libgstreamer-plugins-extra1.0-dev opencl-c-headers
```

On macOS, install the Xcode Command Line Tools and the matching
`gstreamer-1.0-devel-<version>-universal.pkg` development installer. Use the SDK
tools in your build shell.

```sh
export GST_ROOT=/Library/Frameworks/GStreamer.framework/Versions/1.0
export PATH="$GST_ROOT/bin:$PATH"
export PKG_CONFIG_PATH="$GST_ROOT/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
```

From the extracted archive, build the executable and use its absolute path
with `-gstreamer`.

```sh
cc -std=c11 -O2 $(pkg-config --cflags gstreamer-video-1.0) \
  playback-gstreamer.c -o snugbutler-gstreamer \
  $(pkg-config --libs gstreamer-video-1.0) -lgstcodecparsers-1.0 -lm
```

For AC-3 and E-AC-3 conversion, also build the Dolby plugin using the archive's
`BUILD.md` and the `gstreamer-build` recipe. Its Go build requires the Go version
listed in the archived module. On macOS, use `-dynamiclib` instead of `-shared`
and name the plugin `libgstsnugdolby.dylib`. Put the plugin in the
`gstreamer-1.0/` directory next to the helper.

## Commercial detection

SnugButler marks ad breaks in **16:9 recordings**, including widescreen SD.
It keeps the original recording intact.

**What you need**

- **Intel GPU on Linux:** Use the `:gpu` Docker image and give it access to the
  Intel GPU on an x86-64 host. The GPU runs the detection models. It can also
  decode and resize the video for analysis using VA-API.
- **Radxa Orion O6 or another supported CIX device:** Use the `:gpu` Docker
  image with access to the CIX NPU and video decoder. The NPU runs the models
  and the video decoder can help with preparation. You don't need the Mali GPU.
- **Apple Silicon Mac:** Run SnugButler natively and install the analysis tools
  separately. By default, the Neural Engine runs MobileNet and the GPU runs
  SigLIP. The CPU prepares the video.

Hardware video preparation works with compatible progressive 8-bit H.264
recordings on builds that include the acceleration. If it can't be used, the
CPU prepares the video. The detection models still need supported hardware.

**Turn it on**

The GPU container prepares the detector and downloads its model inputs in the
background on first startup with supported hardware. Keep the storage mount
to reuse the prepared models. Once setup completes, reload Settings to enable
analysis. Recording and playback are available during setup.

In **Settings → Commercial detection (experimental)**, leave **Hardware** on
**Automatic** and choose when to analyze:

- **After recording** starts once the recording finishes.
- **Prepare while recording** starts some of the work early and saves the
  markers after the recording finishes.
- **Off** disables automatic analysis.

<details>
<summary>Docker setup for Intel and CIX</summary>

In the Docker command above, keep your storage mount and change the image to
`ghcr.io/dlueth/snugbutler:gpu`. Add the options for your hardware **before**
the image name.

For Intel, pass the GPU's render device and its group:

```sh
--device /dev/dri/renderD128 --group-add "$(stat -c %g /dev/dri/renderD128)"
```

For CIX, pass the NPU, decoder and vendor libraries. On Orion the decoder is
usually `/dev/video0` (`mvxdec`). Check `/sys/class/video4linux/video*/name`
if yours differs.

```sh
--device /dev/video0 --device /dev/aipu \
--group-add "$(stat -c %g /dev/video0)" \
-v /usr/share/cix/lib/libnoe.so:/usr/share/cix/lib/libnoe.so:ro \
-v /usr/share/cix/lib/libaipudrv.so:/usr/share/cix/lib/libaipudrv.so:ro
```

If `/dev/aipu` belongs to a different group, add that group too with
`--group-add "$(stat -c %g /dev/aipu)"`.

To compile CIX models, SnugButler needs a Linux AMD64 SDK root filesystem.
Build it from a `linux/amd64` image based on `python:3.10-slim-bookworm`. Install
CixBuilder `6.1.3407.2` from the 25Q3 SDK and its dependencies in the image's
`/usr/local` Python 3.10 environment. Verify `cixbuild -v`, export the prepared
container filesystem with `docker export`, and extract it to a readable directory
on the CIX host. Add the read-only mount below before the SnugButler image name.
A valid cached model build can run without this mount. [Radxa SDK download](https://docs.radxa.com/en/orion/o6/app-development/artificial-intelligence/env-setup#get-the-sdk)

```sh
--mount type=bind,src=/path/to/cix-sdk-rootfs,dst=/opt/cix-sdk,readonly
```

If the settings show that commercial detection is unavailable, check what the
container can see:

```sh
docker exec snugbutler /opt/ad-review/snugbutler-ad-helper capabilities
```

</details>

<details>
<summary>Setup without Docker</summary>

The standalone download contains the SnugButler executable. Set up the matching
detector, models and helper separately, along with its Python dependencies,
GStreamer and Tesseract with German and English data. On Apple Silicon,
use the Apple detector with a Core ML runtime. On Linux, use the
Intel or CIX runtime and give it access to the same devices as above.

Set `SNUGBUTLER_AD_HELPER` to the helper's executable path and
`SNUGBUTLER_AD_ASSETS` to the detector and model directory. If you use a
Python virtual environment, point `SNUGBUTLER_AD_PYTHON` to its Python
executable.

</details>

## Component licenses and sources

[LICENSE.txt](LICENSE.txt) specifies the MIT terms for SnugButler's own
components shipped in official releases, including project-authored scripts.
Access to the private source repository may be granted on request under a
separate agreement.

From version 0.5.16, the matching [GitHub release](https://github.com/dlueth/snugbutler/releases)
provides `LICENSE.txt` and the separate `LICENSES.txt` for bundled third-party
components. Containers include both files under `/usr/share/licenses/snugbutler/`.
When mirroring a binary download, include both license files with it.
For version 0.6.0 and later, the matching GPU source archive includes the
GStreamer build instructions, patches, license texts and corresponding sources
for the GPU image.

## Acknowledgements

Thanks, easy4me, for co-developing SnugButler’s initial DVB and SAT>IP support. Your experience from [Telerising API](https://github.com/sunsettrack4/telerising-api) and [easyEPG](https://github.com/sunsettrack4/easyepg) and the findings you shared helped shape SnugButler’s provider integrations. Thanks also for testing the app so thoroughly and sharing your feedback.

Thanks, balou, for thoroughly testing DVB support and reporting what worked and where you ran into problems.
