# Comp

Independent node-based compositing software for everyone.

Key, roto, paint, track and build 3D projections on Windows, macOS and Linux.

[Download Comp 0.2.1 beta](#downloads) · [Features](#features) · [Release notes][comp-release] · [Screenshots](#screenshots) · [AI setup](#ai-setup) · [Community](#community-and-support)

![Comp workspace with a sunset composite, node graph and parameter controls.](./screenshots/comp-workspace.webp)

<a id="comp-02-features"></a>

## Features

### Footage, node graphs and playback

- **Browse footage.** Preview sequences and inspect EXR passes before importing. Import stills and sequences from paths with non-Latin file or folder names. **Favorites** reopens saved locations. **Stop** ends a scan and keeps its results. Right-click a result to open it, show it in your file browser, copy its path or add it to Favorites.
- **Wire a graph.** By default, you can drag wires the traditional way or click two ports in turn. Drag an existing wire to reconnect it. For drag-only wiring, enable **Settings → General → Graph editor → Disable click-to-connect**. Drag a node or wire to the edge to scroll the graph.
- **Organize a comp.** Color-code sections of the graph with named backdrops, follow wires with routing dots and identify sources by their thumbnails. Save layouts for reuse. Installed node templates travel with the projects that use them.
- **Compare passes during playback.** Watch the beauty pass in one Viewer and a matte in another with OpenColorIO (OCIO) enabled. The Viewers share work and request just those passes from the same EXR, giving smoother playback on multilayer shots. Lossless caching keeps more frames in memory for scrubbing.

### Color and multilayer compositing

- **Grade and sample color.** Work in 32-bit float. Use Grade for tonal adjustments or HueCorrect to change saturation, luminance and spill by hue. Sample pixels or regions in the Viewer. The HDR Color Picker includes an HSV wheel, a CIE u′v′ diagram with gamut overlays, temperature and tint controls, and saved colors.
- **Build mattes and combine passes.** CombineChannels turns selected object mattes into one alpha. CombineLayers blends passes by matching channel names. Press **K** over the graph to add **Copy** and put a matte into a plate’s alpha. Shuffle, ChannelMerge and ChannelModify give you control over individual channels.
- **Composite and deliver.** Merge HDR plates through masks and keep overscan for downstream transforms. Render a still or an image sequence as OpenEXR, PNG or JPEG.

### Keying, roto and tracking

- **Pull a key and clean its edges.** Combine screen samples with MultiKeyer or use CCkey for local AI green-screen keying. Despill, apDespill and CCdespill remove spill. EdgeReconstruct recovers foreground color, and BlendSpill uses nearby clean colors and the final background to blend soft edges into the shot.
- **Roto, paint and track.** Draw and feather animated splines, paint or clone in the Viewer, and track points or planes for stabilization and corner pins. RotoPaint stores tracked motion separately from hand animation. Adjust a Motion Take, mute it, retrack it or bake it into keys.
- **Isolate moving subjects.** With local SAM3 in AutoMatte, box a subject to follow it beyond the selection, or use a text prompt to pick up subjects entering later. AutoMatte gives you one combined matte by default, with separate object mattes available when you need them. MatAnyone2 refines edges over time.

### Transforms, lenses and image filters

- **Reframe a plate.** Scale, rotate and corner-pin with a fast preview while dragging. Release to see the result with your chosen resampling filter. A 2K resize-and-rotate test on Apple silicon measured a 3× speedup with Cubic filtering and 4× with Lanczos4.
- **Match lenses and depth of field.** Undistort and redistort with nine 3DE lens models, including animated coefficients from supported `.nk` lens exports. Warp with GridWarp, STmap or iDistort. Shape elliptical or swirling bokeh with Defocus. With a depth map, Defocus can rebuild the background behind an out-of-focus subject to soften its cutout edge. Preview the mask to see where reconstruction applies.
- **Denoise and finish.** Denoise reduces grain across frames. With **Adaptive Multiscale Denoise**, sample a patch of grain, lock the profile for the shot and tune fine, medium and coarse noise independently. Finishing filters let you match plate grain, soften matte edges, add directional blur or create glows and light shafts.

### Animation, retiming and 3D

- **Animate and retime.** Edit curves and fractional-frame keys. Link parameters with supported ExprTK or Tcl expressions that follow node renames and duplication. Generate forward and backward motion vectors with MotionVector and use them in VectorBlur. FrameHold can smooth a retime and reduce ghosting where objects cross.
- **Project onto cards.** Import FBX or Alembic cameras. Freeze or offset camera and lens animation without moving the original keys. Project images onto cards, render camera and card motion blur, and keep overscan or crop to format. Preserve the source layers and output depth plus per-object UV, motion-vector and alpha passes.

## Screenshots

Select a preview to open the full-size screenshot.

| 3D projections | Keying and edge treatment |
| :---: | :---: |
| [![3D projections](./screenshots/thumbnails/comp-3d-projections.webp)](./screenshots/comp-3d-projections.webp) | [![Keying and edge treatment](./screenshots/thumbnails/comp-keying.webp)](./screenshots/comp-keying.webp) |
| **AutoMatte** | **[Color Picker](./screenshots/comp-color-picker.webp) and [HueCorrect](./screenshots/comp-huecorrect.webp)** |
| [![AutoMatte](./screenshots/thumbnails/comp-automatte.webp)](./screenshots/comp-automatte.webp) | [![Color Picker and HueCorrect side by side](./screenshots/thumbnails/comp-color-tools.webp)](./screenshots/comp-color-tools.webp) |
| **Graph editor and backdrops** | **Content browser** |
| [![Graph editor and backdrops](./screenshots/thumbnails/comp-node-graph.webp)](./screenshots/comp-node-graph.webp) | [![Content browser](./screenshots/thumbnails/comp-content-browser.webp)](./screenshots/comp-content-browser.webp) |

## Downloads

**Comp 0.2.1 beta** · Released November 29, 2026 · Free to use · [Read the release notes][comp-release]

| Platform | Download | Alternative | SHA-256 |
| --- | --- | --- | --- |
| Windows x64 | [ZIP · 1.89 GB][comp-windows-zip] | — | [Checksums][comp-windows-checksums] |
| macOS Apple Silicon | [DMG · 96.8 MB][comp-macos-dmg] | [ZIP · 84.0 MB][comp-macos-zip] | [Checksums][comp-macos-checksums] |
| Linux x86-64-v2 | [AppImage · 2.10 GB][comp-linux-appimage] | [tar.xz · 1.97 GB][comp-linux-tar] | [Checksums][comp-linux-checksums] |

[Download the AI model bundle (ZIP)](https://huggingface.co/buckets/kamaz01/comp_bundles/resolve/comp_ai_bundles.zip) · [All Comp and Worker releases](https://github.com/ukmsz/Comp-releases/releases)

<!-- Comp release URLs -->

[comp-release]: https://github.com/ukmsz/Comp-releases/releases/tag/comp-0.2.1-beta
[comp-windows-zip]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-windows-beta-rev-36aeb4e.zip
[comp-windows-checksums]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-windows-beta-rev-36aeb4e.sha256
[comp-macos-dmg]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-macos-beta-rev-e537332.dmg
[comp-macos-zip]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-macos-beta-rev-e537332.zip
[comp-macos-checksums]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-macos-beta-rev-e537332.sha256
[comp-linux-appimage]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-linux-beta-rev-36aeb4e.AppImage
[comp-linux-tar]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-linux-beta-rev-36aeb4e.tar.xz
[comp-linux-checksums]: https://github.com/ukmsz/Comp-releases/releases/download/comp-0.2.1-beta/comp-0.2.1-linux-beta-rev-36aeb4e.sha256

### Linux baseline

| Requirement | Baseline |
| --- | --- |
| CPU | 64-bit Intel/AMD, **x86-64-v2** |
| glibc | **2.34+** |
| C++ runtime | `GLIBCXX_3.4.29`, `CXXABI_1.3.13` |
| Target distributions | **Ubuntu 22.04+**, **Debian 12+**, **Rocky/AlmaLinux 9+** |

## AI setup

<a id="local-ai-in-comp-02"></a>

### Local AI in Comp

Comp includes the runtime for local AI. The app and the optional AI Worker use the same model archive. [Download the model bundle (ZIP)](https://huggingface.co/buckets/kamaz01/comp_bundles/resolve/comp_ai_bundles.zip).

1. Extract `comp_ai_bundles.zip`, keeping each model folder's manifest and required assets together.
2. Select the extracted `sam3` and `mat2` folders in **Local AI settings** for the models you want to use.
3. Enable the models and save. Resolve any initialization error before using them.
4. For CCkey, choose a `1024` or `2048` folder inside `cckey_resolutions_mps` on macOS or `cckey_resolutions_cuda` on Windows or Linux. Match the folder to the inference resolution. The output keeps the source dimensions.

Local AI uses Apple Metal (MPS) on macOS and NVIDIA CUDA on Windows or Linux. AutoMatte can use an external Worker when its local model is disabled. If an enabled local model fails, Comp reports the error. CCkey runs locally only.

### Optional AI Worker 0.1.2

Worker 0.1.2 runs SAM3 and MatAnyone2 in a separate process for AutoMatte. It can run on the same computer or another machine. For a remote Worker, allow for the time it takes to transfer frames.

| Platform | Download | Alternative | SHA-256 |
| --- | --- | --- | --- |
| Windows, CPU/CUDA | [ZIP](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-Windows-CPU-CUDA-local-20260731-1520.zip) | — | [Checksums](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-Windows-SHA256SUMS.txt) |
| macOS, CPU/MPS | [DMG](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-macOS-20260802-1712.dmg) | [ZIP](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-macOS-20260802-1712.zip) | [Checksums](https://github.com/ukmsz/Comp-releases/releases/download/worker-v0.1.2/Worker-macOS-SHA256SUMS.txt) |

[Worker v0.1.2 release notes](https://github.com/ukmsz/Comp-releases/releases/tag/worker-v0.1.2)

Extract the model bundle for the Worker. It uses the `mat2` and `sam3` folders. The CCkey folders are for Comp. [Download the model bundle](https://huggingface.co/buckets/kamaz01/comp_bundles/resolve/comp_ai_bundles.zip).

Keep the model folders and manifests together as shown below.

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

Follow each model's access and license terms. Hugging Face may require sign-in or acceptance of repository conditions before downloading.

## Current limits

- Compositing nodes run on the CPU. The Viewer uses the GPU for display, and local AI has its own GPU runtime.
- Import from `.nk` files is limited to supported 3DE lens exports. Full compositing scripts and gizmos need to be recreated in Comp.
- OFX plugins are not supported.
- 3D scenes contain cameras and cards. Camera import supports perspective cameras and reads the Ogawa format for Alembic files.
- Animated raster-to-shape conversion in RotoPaint is experimental.

## Community and support

For bug reports, include your Comp build, operating system and steps to reproduce the issue.

- [Discord](https://discord.gg/9vgz4Xv655) — questions, workflows and bug reports.
- [LinkedIn](https://www.linkedin.com/in/yuri-radaev) — project updates from Yuri Radaev.
- [Support development](https://buymeacoffee.com/yuri.r) — help fund work on Comp.

## License and credits

Comp uses a proprietary license. See [COMP-LICENSE.txt](COMP-LICENSE.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the application terms and dependency notices.

**CCkey is based on [Corridor Crew Keyer 1](https://github.com/nikopueringer/CorridorKey).** AutoMatte uses [SAM3](https://github.com/facebookresearch/sam3) and [MatAnyone2](https://github.com/pq-yang/MatAnyone2). AI models have separate licenses and access conditions.

### Related projects, papers and dependencies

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
