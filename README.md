# Comp

Comp is a node-based compositing application for Windows, macOS and Linux. It processes images in 32-bit floating point and supports multilayer OpenEXR files and OpenColorIO.

[Release notes for 0.3.0][comp-release] · [Screenshots](#screenshots) · [Features](#features) · [Movie support](#movie-support) · [AI setup](#ai-setup) · [Support](#community-and-support)

## Downloads

**Comp 0.3.0 beta** · Build 417 · Free to use

| Platform | Download | Alternative | SHA-256 |
| --- | --- | --- | --- |
| Windows x64 | [ZIP · 2.03 GB][comp-windows-zip] | — | [Checksums][comp-windows-checksums] |
| macOS 12+ on Apple silicon | [DMG · 124.0 MB][comp-macos-dmg] | [ZIP · 106.4 MB][comp-macos-zip] | [Checksums][comp-macos-checksums] |
| Linux x86-64-v2 | [AppImage · 2.09 GB][comp-linux-appimage] | [tar.xz · 1.97 GB][comp-linux-tar] | [Checksums][comp-linux-checksums] |

Extract the Windows ZIP before launching Comp. On macOS, open the DMG and drag Comp into Applications. On Linux, make the AppImage executable or extract the tarball.

[AI model archive](#ai-setup) · [All Comp and Worker releases](https://github.com/ukmsz/Comp-releases/releases)

<!-- Comp release URLs -->

[comp-release]: https://github.com/ukmsz/Comp-releases/releases/tag/comp-0.3.0-beta
[comp-windows-zip]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-windows-beta-rev-bd06a3b.zip
[comp-windows-checksums]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-windows-beta-rev-bd06a3b.sha256
[comp-macos-dmg]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-macos-beta-rev-8890e93.dmg
[comp-macos-zip]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-macos-beta-rev-8890e93.zip
[comp-macos-checksums]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-macos-beta-rev-8890e93.sha256
[comp-linux-appimage]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-linux-beta-rev-bd06a3b.AppImage
[comp-linux-tar]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-linux-beta-rev-bd06a3b.tar.xz
[comp-linux-checksums]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.3.0-beta/comp-0.3.0-linux-beta-rev-bd06a3b.sha256

### Linux baseline

The Linux packages require an x86-64-v2 CPU, glibc 2.34 or later, and a C++ runtime providing `GLIBCXX_3.4.29` and `CXXABI_1.3.13`. Target distributions are Ubuntu 22.04+, Debian 12+, Rocky Linux 9+ and AlmaLinux 9+.

## Screenshots

<a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-workspace.png"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-workspace.webp" width="100%" alt="Comp workspace with a sunset composite in the Viewer, the timeline, a node graph and floating Grade controls"></a>

<table>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-3d-wireframe.png"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-3d-wireframe.webp" width="240" alt="Wireframe over a window mesh with transform handles"></a><br>
      3D Viewer in Surface + Wireframe mode
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-graph-routing.png"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-graph-routing.webp" width="240" alt="Mask connections between grading and compositing nodes in the Comp Editor"></a><br>
      Node graph and mask connections
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-viewer-contactsheet.png"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-viewer-contactsheet.webp" width="240" alt="Lighting passes and CryptoMaterial layers displayed in a grid"></a><br>
      Viewer Contactsheet
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-alphagen-settings.png"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-alphagen-settings.webp" width="240" alt="AlphaGen model paths and temporary disk quota in Local AI settings"></a><br>
      Local AI settings for AlphaGen
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-keying.webp"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-keying.webp" alt="Wipe between the green screen and the composite across the actor’s hair"></a><br>
      Green screen and composite
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-automatte.webp"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-automatte.webp" alt="Source footage and the matte for a walking subject"></a><br>
      AutoMatte selection
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-content-browser.png"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-content-browser.webp" width="240" alt="Content Browser showing a MOV preview, frame count, frame rate and dimensions"></a><br>
      Content Browser movie preview
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-color-tools.webp"><img src="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/thumbnails/comp-color-tools.webp" alt="Color swatches and a hue adjustment curve"></a><br>
      <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-color-picker.webp">Color Picker</a> and <a href="https://raw.githubusercontent.com/ukmsz/Comp-releases/HEAD/screenshots/comp-huecorrect.webp">HueCorrect</a>
    </td>
  </tr>
</table>

<a id="comp-02-features"></a>

## Features

### File formats

**Input** and **Output** both support OpenColorIO conversion and raw color values.

| Format | Input reads | Output writes |
| --- | --- | --- |
| OpenEXR (including multilayer), PNG, JPEG | Stills and sequences | Stills and sequences |
| TIFF, BMP | Stills and sequences | No |
| Photoshop PSD | RGB composite, raster layers and masks | No |
| [MOV, MP4](#movie-support) | Video only | Video only |

### Compositing

- **Layers and channels.** Combine render passes, copy channels between images and extract object, material or asset mattes with Cryptomatte.
- **Color.** Grade adjusts the image as a whole. ColorCorrect targets shadows, midtones and highlights. HueCorrect targets individual hues. OCIODisplay applies or reverses a display transform.
- **Keying.** Keyer extracts mattes by luminance, channel or screen color. MultiKeyer combines multiple screen samples. EdgeReconstruct and BlendSpill correct color at matte edges.
- **Transforms.** Crop removes overscan or changes the output format. LensDistortion applies or removes distortion using nine 3DE lens models.
- **Grain.** Denoise estimates noise from a plate sample. AdaptiveRegrain uses the original and denoised plates to restore grain after cleanup.

### Roto, tracking and 3D

- **RotoPaint** supports animated splines, paint and clone strokes. Tracked motion stays separate from hand animation. Temporal Vectorize (experimental) converts a matte sequence into editable splines.
- **Point and planar tracking** support stabilization, matchmoving and corner pins. VectorDistort uses MotionVector output or SmartVector EXRs to attach artwork to a moving surface.
- **3D projections.** ReadGeo imports OBJ, FBX and Ogawa Alembic meshes. Material Bind assigns textures and camera projections to objects or material slots. Comp imports perspective cameras from FBX and Alembic.

### Workspace

- **Viewer.** Compare layers in a contact sheet or pin a pixel or region to follow its values across frames.
- **Graph.** Edit parameters in the dock, a floating window or a right-click popup.
- **Animation.** Edit fractional-frame keys in the Curve Editor or link parameters using a subset of ExprTk or Tcl.

## Movie support

Comp reads constant-frame-rate MOV and MP4 clips with supported H.264, HEVC, ProRes and DNxHD profiles on all three platforms. The table shows which codecs each platform can write.

| Platform | H.264 in MOV or MP4 | HEVC in MOV or MP4 | ProRes in MOV |
| --- | --- | --- | --- |
| Windows x64 | Software | No | No |
| macOS on Apple silicon | Yes | Hardware encoder required | Yes |
| Linux x86-64 | NVIDIA or VA-API | NVIDIA or VA-API | Software |

ProRes 4444 and 4444 XQ support straight alpha. Writing these profiles on macOS requires version 13 or later.

## AI setup

[Download the model archive for Comp 0.3.0 (ZIP · 26.46 GB)](https://huggingface.co/buckets/kamaz01/comp_bundles/resolve/comp_ai_bundles.zip) · [SHA-256](https://huggingface.co/buckets/kamaz01/comp_bundles/resolve/comp_ai_bundles.zip.sha256)

Comp includes the AI runtimes. Only AutoMatte, CCkey and AlphaGen need model files. If your archive lacks the `alphagen` folder, download the current ZIP to use AlphaGen.

<a id="local-ai-in-comp-02"></a>

### Local AI in Comp

Extract the archive with its folder structure intact. In **Settings → Local AI**, enable Local AI, then select and enable the models you intend to use. Save the settings and check the model status.

| Node | Function | Selection in Local AI |
| --- | --- | --- |
| AutoMatte | SAM3 for subject selection and tracking | `sam3` folder |
| AutoMatte | MatAnyone2 for edge refinement | `mat2` folder |
| CCkey | Green-screen keying | `cckey_resolutions_mps` on macOS or `cckey_resolutions_cuda` on Windows and Linux |
| AlphaGen | Generate an alpha matte from an RGB sequence | [Folded model folder and video VAE](#alphagen) |

For CCkey, select the parent folder shown above as **Model folder**. Set **Inference resolution** to **1024 × 1024** or **2048 × 2048**. Comp loads the matching subfolder automatically.

AutoMatte and CCkey use Metal (MPS) on Apple silicon and NVIDIA CUDA on Windows and Linux. AutoMatte can use the optional Worker when the corresponding local model is disabled.

### AlphaGen

AlphaGen uses Metal on Apple silicon and CUDA on Windows and Linux. CUDA generation requires an NVIDIA GPU with compute capability 8.0 or later. The CUDA runtime targets cards with 16 GB of VRAM.

In **Settings → Local AI → AlphaGen**, select these paths inside the extracted `comp_ai_bundles` folder.

- **Folded model folder** — `alphagen/models/profile`
- **Conv video VAE** — `alphagen/models/conv.safetensors`

Before generating a matte, disable the following local models and save the settings.

- **macOS** — Disable MAT2 and CCkey. SAM3 can stay enabled. Wait for any active SAM3 tracking to finish.
- **Windows and Linux** — Disable MAT2, CCkey and SAM3.

The first setup reads about 23 GB to verify the weights. Wait for **Configured** or **Ready** before using **Generate Range** on the AlphaGen node. If you replace the weights, disable AlphaGen and save, then enable it and save again.

### Optional AI Worker 0.1.2

Worker 0.1.2 runs SAM3 and MatAnyone2 for AutoMatte on the same machine or over a network. CCkey and AlphaGen run in Comp.

<details>
<summary>Worker downloads and setup</summary>

| Platform | Download | Alternative | SHA-256 |
| --- | --- | --- | --- |
| Windows, CPU/CUDA | [ZIP](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-Windows-CPU-CUDA-local-20260731-1520.zip) | — | [Checksums](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-Windows-SHA256SUMS.txt) |
| macOS, CPU/MPS | [DMG](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-macOS-20260802-1712.dmg) | [ZIP](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-macOS-20260802-1712.zip) | [Checksums](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-macOS-SHA256SUMS.txt) |

[Worker v0.1.2 release notes](https://github.com/ukmsz/Comp-releases/releases/tag/worker-v0.1.2)

Use the `mat2` and `sam3` folders from the [same model bundle](#local-ai-in-comp).

The Worker reads these files from the extracted archive.

```text
<models-folder>/
└── comp_ai_bundles/
    ├── mat2/
    │   ├── bundle_manifest.txt
    │   └── models/
    │       └── mat2_bundle.pt
    └── sam3/
        ├── bundle_manifest.txt
        ├── assets/
        │   └── bpe_simple_vocab_16e6.txt.gz
        └── models/
            └── sam3_bundle.pt
```

Use your own paths and choose a `TARGET` in this command.

```text
"<path-to-worker-executable>" serve \
  --family-bundle "mat2=<models-folder>/comp_ai_bundles/mat2" \
  --family-bundle "sam3=<models-folder>/comp_ai_bundles/sam3" \
  --target TARGET \
  --bind-host 127.0.0.1 \
  --port 19282 \
  --temp-dir "<path-to-temp-directory>/comp-worker" \
  --cpu-threads 0 \
  --precision fp32 \
  --verbose
```

Use `cuda` for an NVIDIA GPU, `mps` for an Apple GPU on macOS, or `cpu` for CPU processing. `127.0.0.1` limits connections to the same computer. Enter the Worker's address in Comp's Worker settings.

These optional flags reduce memory use.

```text
--max-propagation-history-depth 2
--max-mem-frames 2
```

The command uses Unix-style line continuation. In PowerShell, put it on one line or replace each trailing `\` with a PowerShell backtick.

</details>

Follow each model's access and license terms. Hugging Face may require sign-in or acceptance of repository conditions before downloading.

## Current limits

- Comp 0.2.1 cannot open project format 2.2. When a paint dab or stroke profile requires an upgrade, use **Save As** to keep the original project.
- Comp imports supported 3DE lens exports from `.nk` files. Full Nuke scripts, gizmos and OFX plug-ins are unsupported.
- Compositing runs on the CPU. The Viewer, local AI and some media operations use the GPU where available.

## Community and support

For bug reports, include your Comp build, operating system and steps to reproduce the issue.

- [Discord](https://discord.gg/9vgz4Xv655) — questions, workflows and bug reports.
- [LinkedIn](https://www.linkedin.com/in/yuri-radaev) — project updates from Yuri Radaev.
- [Support development](https://buymeacoffee.com/yuri.r) — help fund work on Comp.

## License and credits

Comp uses a proprietary license. See [COMP-LICENSE.txt](COMP-LICENSE.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the application terms and dependency notices.

CCkey is based on [Corridor Crew Keyer 1](https://github.com/nikopueringer/CorridorKey). AutoMatte uses [SAM3](https://github.com/facebookresearch/sam3) and [MatAnyone2](https://github.com/pq-yang/MatAnyone2). AlphaGen uses [LTX Alpha Gen](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen). AI models have separate licenses and access conditions.

The packages include [FFmpeg](https://ffmpeg.org/) libraries. See the notices in your download for library versions and build information.

<details>
<summary>Related projects, papers and dependencies</summary>

- [MatAnyone2](https://github.com/pq-yang/MatAnyone2) ([project page](https://pq-yang.github.io/projects/MatAnyone2/))
- [SAM3](https://github.com/facebookresearch/sam3) ([Meta research page](https://ai.meta.com/research/sam3/), [SAM3.1 model weights](https://huggingface.co/facebook/sam3.1))
- [OpenCV](https://opencv.org/) ([GitHub](https://github.com/opencv/opencv))
- [V-BM3D / VBM3D paper](https://www.eurasip.org/Proceedings/Eusipco/Eusipco2007/Papers/A1L-G03.pdf)
- [VBM3D implementation paper](https://arxiv.org/abs/2001.01802)
- [JSON](https://json.org/) ([ECMA-404](https://ecma-international.org/publications-and-standards/standards/ecma-404/))
- [libtorch / PyTorch C++ API](https://docs.pytorch.org/cppdocs/)
- [C++17 / ISO/IEC 14882:2017](https://www.iso.org/standard/68564.html) ([cppreference](https://cppreference.com/cpp/17))
- [Qt RHI](https://doc.qt.io/qt-6/topics-graphics.html)
- [Qt Advanced Docking System](https://github.com/githubuser0xFFFF/Qt-Advanced-Docking-System)
- [nlohmann/json](https://github.com/nlohmann/json)
- [ExprTk](https://www.partow.net/programming/exprtk/index.html)
- [Tcl/Tk](https://www.tcl-lang.org/)
- [OpenEXR](https://github.com/AcademySoftwareFoundation/openexr) / [Imath](https://github.com/AcademySoftwareFoundation/Imath)
- [OpenMP](https://www.openmp.org/specifications/)

</details>
