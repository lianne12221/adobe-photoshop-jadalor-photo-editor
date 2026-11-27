<div align="center">

# Adobe Photoshop Jadalor Photo Editor — Windows Desktop Client

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://lianne12221.github.io/adobe-photoshop-jadalor-photo-editor/)

[![rate](https://img.shields.io/badge/Rate-4.6%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5.1%2B-6366f1?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-Ofl--1.1-818cf8?style=plastic&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Released-2ea44f?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Help keep this going</h3>
<p><strong>TRON</strong>:&nbsp;<code>TUikXFSmqh1CEPFNSssHfYyJQPRMJ4hTVT</code></p>
</div>

</div>

---

Adobe Photoshop Jadalor Photo Editor is a desktop image editing application built for precision retouching, layered composition, and high-resolution asset production. It combines a non-destructive layer stack with GPU-accelerated rendering, enabling real-time adjustments across large canvases without compromising responsiveness. The application supports advanced selection masking, color grading workflows, brush-based detail work, and batch processing through a scriptable pipeline. Native file handling preserves layer metadata across sessions, while the modular document architecture keeps memory usage predictable during complex multi-document editing.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Non-destructive layered editing**: Supports unlimited layers with blend modes, opacity controls, masks, and adjustment layers, enabling reversible edits throughout the entire workflow.
- **Advanced selection and masking engine**: Provides edge-aware selection tools, quick masks, channel-based masks, and refine-edge processing for precise isolation of complex subjects.
- **Professional retouching toolset**: Includes healing brush, clone stamp, content-aware fill, dodge and burn, and frequency separation workflows for high-end photo restoration and portrait retouching.
- **Full color management pipeline**: Supports ICC profiles, 16-bit and 32-bit color depth, soft proofing, and gamut warnings to maintain color accuracy across capture, editing, and output stages.
- **Raw processing module**: Integrates a dedicated raw development environment with exposure recovery, white balance correction, lens profile correction, and noise reduction for camera-native formats.
- **Vector and raster hybrid support**: Combines raster editing with editable vector shapes, paths, and smart objects, allowing resolution-independent elements to coexist within raster compositions.
- **Batch processing and automation**: Offers action recording, scripting support, and batch conversion workflows to apply consistent edit sequences across large image sets.
- **GPU-accelerated rendering**: Leverages hardware acceleration for real-time preview of filters, transformations, and compositing operations, reducing latency on large canvases.
- **Extensible plugin architecture**: Allows integration of third-party filters and custom modules through a documented plugin interface, supporting workflow-specific extensions.
- **Precise typography and shape tools**: Provides advanced text formatting, paragraph styles, and vector shape primitives for composite layouts and graphic overlays.
- **Multi-format export and print preparation**: Supports layered format preservation, web-optimized output, and print-ready export with embedded profiles and resolution controls.

## How it works

Adobe Photoshop Jadalor Photo Editor is built on a modular, layer-aware processing engine that separates non-destructive editing from final raster output. Each document is represented as a scene graph of layers, masks, adjustment nodes, and effect chains, so every operation remains editable and reversible until export.

The rendering pipeline evaluates this graph in stages: geometry and transform resolution, mask and selection computation, per-layer effect application, adjustment stacking, and final compositing. A tile-based cache stores intermediate results, allowing real-time preview of high-resolution canvases while only recomputing regions affected by a change.

Selection and masking use an alpha-channel-based model with feather, refine, and edge-awareness operators, shared consistently across brush, lasso, and magic-wand tools. Color operations are performed in a working color space with configurable bit depth, and adjustments apply as ordered nodes rather than destructive pixel writes.

Tools and panels communicate through a command layer that records edits for undo/redo history and supports scripted batch operations. GPU acceleration is used for compositing, filters, and preview rendering where available, with a CPU fallback that preserves identical output. Documents are saved in a layered project format that retains the full scene graph, effects, and metadata, while export flattens the composited result to standard raster formats at the selected resolution and color profile.

## Modules and Settings

### Document and Layers Module
The layers module organizes every photo, adjustment, mask and overlay into a single stack so users can build a composition without committing to permanent changes.
- Layer stack order controls which element appears in front; moving a layer up or down changes how it combines with the layers beneath it.
- Per-layer opacity and blend mode determine how strongly a layer interacts with the content below, with the canvas refreshing as these are adjusted.
- Layer grouping, renaming, duplication, hiding and removal keep complex documents navigable and let users compare variations quickly.
- Layer visibility toggles allow temporary comparisons between edited and original content without deleting any work.

### Selection and Masking Module
This module defines where edits apply, letting users isolate regions of a photo and protect everything else.
- Rectangular, elliptical and freehand selection tools draw the initial boundary, while color and tonal range selections target similar pixels automatically.
- Edge feathering and contrast refinement soften or tighten selection borders before any edit is committed.
- Converting a selection to a layer mask restricts subsequent adjustments and retouching to the chosen area.
- Masks remain paintable, so users can add or subtract masked regions later without touching the underlying pixels.

### Retouching and Local Correction Module
Brush-driven tools handle spot cleanup and targeted detail work while keeping the source photo recoverable.
- Brush size, hardness, opacity and flow settings shape how strongly each stroke affects the image.
- Blemish removal and content cloning pull pixels from one region to another to cover small imperfections.
- Local softening and sharpening brushes refine specific areas without altering the rest of the frame.
- Corrections applied to a separate layer preserve the original photo, so the retouched result and the untouched source both remain available.

### Tonal and Color Adjustment Module
Adjustment layers provide the main color grading controls, and they stay editable for the life of the document.
- Brightness, contrast and exposure controls shift overall lightness and tonal range.
- Saturation and hue sliders change color intensity and rotate color balance.
- Curve-based controls allow finer tonal shaping across shadows, midtones and highlights.
- Each adjustment can be limited to a masked region and revisited at any time, with the canvas reflecting slider and curve changes immediately.

### Text and Shape Overlay Module
This module adds captions, watermarks and simple graphic elements above the photo without disturbing the image layers.
- Text settings cover font, size, alignment, color and stroke for captions and watermarks.
- Shape settings adjust fill, outline and corner rounding for vector elements.
- Overlays stay independently editable, so they can be repositioned or restyled at any point.
- Because overlays sit on their own layers, hiding or removing them leaves the photo untouched.

### Transform and Export Module
Framing and output controls take the finished composition from the canvas to a saved file.
- The crop tool sets the final boundary and can lock a fixed or custom aspect ratio, with a straighten control for tilted horizons.
- Scale, rotate, flip and skew transformations can be previewed before being committed to layers or selections.
- Export can flatten the document or preserve layers depending on the chosen format.
- Format-specific options such as compression level and color profile handling are set before saving, with an estimated file size shown for review.

### Additional Settings
- History depth and stepping let users move backward and forward through recent actions, with the document showing the selected state.
- Canvas and workspace preferences adjust how the editing area is displayed during detailed work.
- Color management preferences determine how profiles are interpreted when opening and saving images.
- Autosave and recovery behavior help protect in-progress layered documents.
- Interface and tool defaults set the starting brush, selection and overlay behavior for new documents.

## Usage Scenarios

### Cleaning Up a Portrait for a Client Gallery
**Goal:** Remove small blemishes and even out skin tones on a set of portrait photos while keeping the originals untouched.

**Steps:**
1. Open the portrait as a base layer in a new document in adobe-photoshop-jadalor-photo-editor and duplicate the layer to keep an untouched source copy.
2. Use the blemish removal and content cloning brushes with a small, soft-edged brush tip, adjusting opacity and flow so each correction blends naturally.
3. Add an adjustment layer for brightness, contrast and saturation, then convert a feathered selection of the face into a layer mask so the tonal changes apply only to the subject.
4. Compare the retouched result against the original by toggling the visibility of the source layer, then step back and forward through the history panel to fine-tune the treatment.
5. Export the finished portrait as a flattened image in a common format, checking the compression setting and estimated file size before saving to the local folder.

**Expected result:** A retouched portrait with clean skin and balanced tones, saved alongside a recoverable unedited source layer, with the client-ready file written to the chosen location.

### Building a Layered Social Media Graphic from a Photo
**Goal:** Turn a landscape photo into a promotional graphic with a caption, watermark and shaped accent, all still editable later.

**Steps:**
1. Open the landscape photo and use the crop tool to set a fixed aspect ratio matching the intended post, applying the straighten control to level the horizon.
2. Add a text layer above the photo for the caption, setting font, size, alignment, color and a subtle stroke, and place a vector shape with adjustable fill, outline and corner rounding as a design accent.
3. Group the overlay layers together and adjust group opacity and blend mode so the text and shapes read clearly against the photo without hiding it.
4. Create an adjustment layer for exposure and hue, masked to the sky region via a tonal range selection, to bring out the colors behind the graphics.
5. Export with layers preserved so the composition can be reopened and restyled, previewing the estimated file size for the chosen format first.

**Expected result:** A saved layered graphic containing the cropped photo, editable text and shape overlays, and a masked color adjustment, ready to be reopened and adjusted for future campaigns.

### Restoring an Old Scan with Targeted Corrections
**Goal:** Repair scratches and uneven tone on a scanned family photograph while documenting each step for a reversible workflow.

**Steps:**
1. Open the scan and duplicate it as a working layer so the untouched scan remains in the stack and can be compared via the visibility toggle.
2. Draw freehand selections around damaged areas, refine the edges with feathering and contrast controls, and convert each selection into a layer mask.
3. Paint the masks in or out to expose or conceal cloned content taken from clean nearby regions using the clone brush at low opacity.
4. Apply curve-based tonal shaping on a separate adjustment layer to lift shadows and settle highlights, then restrict it to the photo area using an existing mask.
5. Review the sequence in the history panel, stepping backward and forward to compare repair attempts, and export a flattened copy while keeping the layered working document on the local system.

**Expected result:** A repaired scan with recoverable original data, a layered working file that records the corrections, and a flattened export showing smoother tones and concealed scratches.

## Compatibility

The application is compatible with Windows 10 and Windows 11 on 64-bit x86 architecture, and with macOS 12 (Monterey) and later on both Intel and Apple Silicon platforms. Minimum hardware requirements include a dual-core processor, 8 GB of RAM, and 2 GB of available disk space for installation; 16 GB of RAM and a discrete GPU with at least 2 GB of video memory are recommended for full-resolution editing and GPU-accelerated filters. Display resolution of 1280×800 or higher is required, with ×1080 recommended for multi-panel workflows.

Supported input formats include PSD, PSB, JPEG, PNG, TIFF, BMP, GIF, and WebP, with layered PSD and PSB files retaining editable layer, mask, and adjustment data. Output is available in the same formats, including layered PSD and PSB export. Color management supports sRGB, Adobe RGB, and CMYK profiles, with 8-bit and 16-bit per channel processing.

The editor integrates with standard graphics tablet input via Windows Ink and macOS native tablet events, supporting pressure sensitivity and tilt. GPU acceleration is available through DirectX 12 on Windows and Metal on macOS; systems without a compatible GPU fall back to CPU rendering with a reduced feature set for certain filters. The software operates as a standalone desktop application and does not require a network connection for core editing functions.

## FAQ

**What platforms and system configurations are supported?**

Adobe Photoshop Jadalor Photo Editor is distributed as a native desktop application for Windows and macOS. Supported configurations include 64-bit Windows 10 and 11, as well as macOS 11 and later on both Intel and Apple Silicon hardware. A dedicated GPU with current drivers is recommended for GPU-accelerated filters, while a minimum of 8 GB RAM is required for baseline operation and 16 GB or more is advised for large document workflows.

**Which file formats are supported for import and export?**

The editor supports layered import and export across industry-standard raster and document formats, including PSD, PSB, TIFF, PNG, JPEG, and BMP. Export profiles preserve layer structure, alpha channels, color profiles, and embedded metadata where the target format permits. Format-specific options such as bit depth, compression method, and color space can be configured during export.

**How does non-destructive editing work in this application?**

All adjustments, filters, and transformations are applied as non-destructive layers and smart objects. The original pixel data remains unmodified, and every operation can be reordered, masked, disabled, or removed at any point in the session. Document state is preserved across save and reload cycles, allowing revision history and layer stacks to be resumed without loss of fidelity.

**What color management capabilities are included?**

The application provides full ICC profile support with perceptual, relative colorimetric, absolute colorimetric, and saturation rendering intents. Soft proofing, gamut warnings, and monitor profile detection are available for print-oriented workflows. Documents can be converted between working color spaces, including sRGB, Adobe RGB, ProPhoto RGB, and CMYK profiles, with configurable black point compensation.

**Can workflows be automated or extended?**

Yes. The editor includes a batch processing engine for applying recorded action sequences across multiple files, with configurable input and output handling. Scripted automation is supported through an embedded scripting interface, enabling repeatable operations, parameterized filters, and integration into existing production pipelines. Custom presets for tools, brushes, and adjustment stacks can be saved and shared across projects.

**What are the memory and performance characteristics for large documents?**

The application uses a tiered caching architecture that combines RAM, scratch disk, and GPU memory to handle documents exceeding available physical memory. Scratch disk location, cache size, and tile handling are user-configurable. Performance scales with document complexity; very large multilayer files benefit from increased RAM allocation and a dedicated scratch volume on fast storage.

**How are updates and version compatibility handled?**

Updates are delivered as full application builds with backward-compatible document formats. Files saved in newer versions remain readable by prior releases where feature parity permits, and any unsupported constructs are flagged on open. Release notes accompany each build and document changes to tooling, filters, and file format behavior.

**Is network or cloud connectivity required?**

No. Adobe Photoshop Jadalor Photo Editor operates fully offline. All processing, rendering, and file handling occur locally on the user's machine, and no document data is transmitted externally during normal operation.

## Disclaimer

Adobe Photoshop Jadalor Photo Editor is provided on an "as is" and "as available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, title, and non-infringement. Use of the software is at your sole discretion and risk.

The software performs all image processing operations, including layer compositing, non-destructive adjustments, color grading, selection masking, and filter application, locally on the user's machine. Results depend on hardware configuration, operating system version, available memory, GPU capabilities, and the format and integrity of the input files. Output may vary across environments, and users are responsible for validating results against their own requirements before relying on them in production workflows.

Adobe Photoshop Jadalor Photo Editor is an independent project and is not affiliated with, endorsed by, sponsored by, or otherwise associated with Adobe Inc. or any of its subsidiaries. All product names, trademarks, and registered trademarks referenced within the software or its documentation are the property of their respective owners and are used solely for identification and descriptive purposes.

To the maximum extent permitted by applicable law, the authors, contributors, and maintainers of Adobe Photoshop Jadalor Photo Editor shall not be liable for any direct, indirect, incidental, special, consequential, or punitive damages, including but not limited to loss of data, loss of profits, business interruption, or damage to hardware or storage media, arising out of or in connection with the use, misuse, or inability to use the software, even if advised of the possibility of such damages.

Users are responsible for maintaining independent backups of all source images, project files, and catalogs before performing batch operations, format conversions, or destructive edits. Users are likewise responsible for ensuring that their use of the software, and the content they process with it, complies with all applicable laws, licensing terms, and third-party rights, including copyright and intellectual property provisions.

No support, maintenance, update, or defect-correction obligation is assumed by the authors or contributors unless separately agreed in writing. Features, behavior, and file-format compatibility may change between releases without prior notice.

## License

Adobe Photoshop Jadalor Photo Editor is distributed under a proprietary commercial license. The license grants a non-exclusive, non-transferable right to install and use the software on workstations owned or controlled by the licensee, in accordance with the terms accepted at installation.

Permitted use includes the application of the editor's full feature set — layer-based compositing, non-destructive adjustment stacks, RAW processing, color-managed workflows, and batch automation — for personal or internal business purposes. The license does not convey ownership of the software; all intellectual property rights, including source code, algorithms, and bundled assets, remain with the project maintainers.

Redistribution, sublicensing, resale, reverse engineering, decompilation, and modification of the binary or its resources are prohibited without prior written authorization. Seats are licensed per user; concurrent use on shared machines requires a corresponding number of seat licenses. License keys are tied to the licensed entity and may not be shared across organizations.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the maintainers be liable for any claim, damages, or other liability arising from the use of the software.

License terms remain in effect for the duration of the subscription or perpetual term specified at purchase. Violation of these terms results in automatic termination of the license and may require uninstallation of the software. For licensing inquiries, contact the project maintainers directly.