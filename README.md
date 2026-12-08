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

Run the executable from a terminal. On Linux and macOS, use the actual filename in both commands. This example uses Linux x86-64.

```sh
chmod +x ./snugbutler.linux.amd64
./snugbutler.linux.amd64 -storage ./storage
```

On Windows x86-64, open PowerShell in the download folder and run `.\snugbutler.windows.amd64.exe -storage .\storage`.

### Docker on Linux

The host network lets compatible TV clients discover SnugButler on the LAN. The bind mount keeps your settings and recordings when you replace the container.

```sh
mkdir -p storage
docker run -d --name snugbutler --restart unless-stopped --pull always \
  --network host --user "$(id -u):$(id -g)" \
  --mount type=bind,source="$(pwd)/storage",target=/storage \
  ghcr.io/dlueth/snugbutler:latest
```

## Set up your first playlist

Open [http://localhost:49494](http://localhost:49494). From another device on your network, use the server's LAN address and port `49494`.

1. Under **Configuration → IPTV**, add your TV source and enter its credentials if required. Supported sources include Zattoo (including 1&1 TV, WWZ Blizz TV, SAK TV, senseLAN NexTV and wambo TV), Teleboy, waipu.tv, blue TV, M3U and Xtream. Channel availability depends on your source and subscription.
2. Under **Configuration → EPG**, add and enable a programme guide source. Confirm the channel matches under **Assignments**.
3. Under **Configuration → Playlists**, create a playlist, add channels and enable at least one playlist user. Enable the interfaces you want to use in the playlist settings.

Keep the service on a trusted network. To protect the web interface from first startup, set both `SNUGBUTLER_USER` and `SNUGBUTLER_PASSWORD` in the process or container environment.

Keep `storage` when updating. For a full backup, stop SnugButler and copy the storage directory and any separately configured recording directory.

### Connect a TV player or media server

SnugButler serves M3U playlists with XMLTV guide data and supports Xtream players. It can act as a TVHeadend-compatible backend (HTSP and HTTP), a Jellyfin-compatible TV backend, or a virtual HDHomeRun tuner for Plex Media Server.

For playlist-based playback, use VLC with the M3U link, or use M3U and XMLTV in Sparkle TV or Kodi with IPTV Simple Client. Sparkle TV also supports Xtream.

Tested HTSP clients include Kodi with the TVHeadend PVR add-on, Fluxceiver and Sparkle TV. Moonfin 3.1.1 was tested on macOS through the Jellyfin-compatible interface.

## Commercial detection

SnugButler marks ad breaks in **16:9 recordings**, including widescreen SD.
It keeps the original recording intact.

**What you need**

- **Intel GPU on Linux:** Use the `:gpu` Docker image and give it access to the
  Intel GPU. The GPU runs the detection models. It can also decode and resize
  the video for analysis using VA-API.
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

If the settings show that commercial detection is unavailable, check what the
container can see:

```sh
docker exec snugbutler /opt/ad-review/snugbutler-ad-helper capabilities
```

</details>

<details>
<summary>Setup without Docker</summary>

The standalone app needs the matching detector and models, the helper's Python
dependencies, FFmpeg and Tesseract with German and English data. On Apple
Silicon, use the Apple detector with a Core ML runtime. On Linux, use the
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

The matching [GitHub release](https://github.com/dlueth/snugbutler/releases)
provides `LICENSE.txt` and the separate `LICENSES.txt` for bundled third-party
components. Containers include both files under `/usr/share/licenses/snugbutler/`.
When mirroring a binary download, include both license files with it.
For the GPU image, use the FFmpeg source archive from the corresponding release.
It includes the FFmpeg license texts and build instructions for that image.

## Acknowledgements

Thanks to easy4me for his work on [easyEPG](https://github.com/sunsettrack4/easyepg)
and [Telerising](https://github.com/sunsettrack4/telerising-api), and for his
ongoing help with SnugButler.
