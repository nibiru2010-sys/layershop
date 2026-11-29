---
report_id: layershop-video-import-investigation-2026-11-29
title: "LayerShop: generated video import and frame picking"
ticket: "n/a"
issue: "n/a"
date: 2026-11-29
status: final
---

## Summary

LayerShop (the PhotoCraft fork, inspected at `6e777b62b`) already has a Timeline, editable raster video layers, and limited AI-generated GIF animation, but its footage loader does not open ordinary video containers. The user chose import and timeline interaction as the first step, leaving in-app video generation for later while image-side UX work continues. MP4/H.264 is the recommended baseline, with MOV, WebM, and MKV coverage evaluated against real outputs and explicitly documented as container/codec pairs. Prefer shared Craft Rust media libraries over a new decoder or a replacement timeline; validate frame accuracy, memory, and native/wasm compatibility before promising support.

## Scope and priorities

- **User directive (2026-11-29):** “as a start, the ability to load video,clips and interact wirh them through timeline can be a first step, layershop would need to handle the common video,generation vide file formats and  extensions. we still have a lot of ux iteration work in the image side as well.”
- **Investigation recommendation:** start with imported, short generated clips and still selection. Prioritize formats with evidence, preserve existing image workflows, and avoid redesigning the timeline or adding provider setup, accounts, audio editing, MP4 export, or a new native document format in this first pass. This report is not implementation approval or a guarantee of any codec.
- **Evidence limits:** local source and public documentation/manifests only. No binaries built or run, no generation jobs submitted, and no provider clips decoded. No format-frequency or model-quality claims. The standard, hardware limits, and edge cases below are proposals to validate.

## Findings

### LayerShop already holds and displays the frames

- [Timeline panel](../../../crates/ui-egui/src/panels/timeline_ui.rs#L134-L186) has play/pause, next/previous, and scrubbing. [Timeline commands](../../../crates/engine/src/cmd/timeline_cmds.rs#L155-L163) expose navigation to automation. [Video layer mapping](../../../crates/engine/src/cmd/video_cmds.rs#L60-L134) maps the document playhead to each layer's rate and writes back edits. When rates differ, document frame steps can skip or repeat source frames; exact source-frame selection is not automatic.
- [Footage loading](../../../crates/engine/src/cmd/video_cmds.rs#L434-L567) supports stills, numbered image sequences, animated GIF/WebP, and multi-page TIFF; no MP4, MOV, WebM, or MKV decoder is wired here. A sequence has no intrinsic rate in this path: set its rate explicitly to avoid defaulting to 30 fps. GIF/WebP timing is reduced to one rate. [Layer insertion](../../../crates/engine/src/cmd/video_cmds.rs#L570-L603) accepts decoded raster surfaces, creates or grows the Timeline, and selects the new layer. That is the reuse seam.
- [Rasterize Video](../../../crates/engine/src/cmd/video_cmds.rs#L290-L299) keeps the displayed frame but replaces the video layer. [Video Frames to Layers](../../../crates/engine/src/cmd/video_cmds.rs#L702-L727) imports all frames, not selected picks. [Render Video](../../../crates/engine/src/cmd/video_cmds.rs#L738-L831) writes composited numbered images or a looping GIF, not an MP4. [Native conversion](../../../crates/format/src/convert.rs#L233) retains video data in `.pcraft`; [AI docs](../../../docs/ai-generation.md#L175-L189) explain the PSD still-frame fallback. Video layers store full raster surfaces; the existing footage loader has a tile-storage budget, not a promise that all short HD clips are cheap.
- [Animate (GIF)](../../../docs/ai-generation.md#L167-L189) already produces 2–16 frames on supported GPT Image models, lands them in the Timeline, and shows a working generation-to-layer integration pattern. [ComfyUI result parsing](../../../crates/aigen/src/comfy.rs#L1050-L1095) reads the first image from the job outputs; job submission and download exist, but are not a video workflow.

### Sibling reuse: share libraries, not applications

| Source | Verified finding | Relevance |
|---|---|---|
| [FilmCraft](https://github.com/storytold/filmcraft#formats-and-codecs) | Documents own Rust decoding of H.264, HEVC, ProRes, VP8/VP9 and AV1, plus MP4/MOV and WebM/MKV. | Reference for frame timing, color, and decoding fixtures, not a timeline transplant. |
| [EffectCraft manifest](https://github.com/storytold/effectcraft/blob/main/Cargo.toml) | Uses pinned `craft-media`, `craft-video`, `craft-media-source`, `craft-timeline`, and FilmCraft components. | A real sibling integration proves these components are shared; it does not prove they build at LayerShop's pin. |
| [craft-media](https://github.com/storytold/craft-libs/tree/main/crates/media) and [craft-video](https://github.com/storytold/craft-libs/tree/main/crates/video) | Container parsing is separated from optional video decoders. `TrackDecoder` returns display-order frames, supports flush, and exposes frame metadata; the video crate documents wasm support. | Evaluate a narrow, decode-only pin with the selected containers/codecs. Convert color correctly at the LayerShop boundary, rather than treating decoded YUV as sRGB. Verify dependency licenses, codec distribution considerations, native portability, and wasm build/size separately. |
| [ArtCraft Native](https://github.com/storytold/artcraft/tree/main/artcraft-native) | Documents OmniGen video jobs, model capabilities, first/last frames, job progress, and credit estimates. Its in-app video player uses external FFmpeg. | Useful design reference for later generation, not a drop-in player or permission to vendor application code. |

Public sources above were checked 2026-11-29 via web fetch (FilmCraft, ArtCraft, Craft libraries) and targeted static fetch (EffectCraft manifest).

### Candidate format coverage

[Google Veo's image-to-video documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/generate-videos-from-an-image) documents `video/mp4` output, without establishing the exact codec of every output. [ComfyUI Save Video](https://github.com/Comfy-Org/docs/blob/main/built-in-nodes/SaveVideo.mdx) documents MP4, MOV, WebM, and MKV and choices including H.264, AV1, ProRes, and preserving a compatible source stream. These were retrieved 2026-11-29 via targeted static fetch and web fetch, respectively. These sources motivate a test matrix, not universal support claims or a provider prevalence ranking.

| Candidate | Rollout proposal |
|---|---|
| `.mp4` / H.264 SDR | First compatibility gate. Include real outputs and synthetic reference files with reordered frames, common rates, different aspect ratios, and an audio track that the importer may ignore. Probe actual provider files, not just their extensions. |
| `.mov` / H.264 or ProRes; `.mp4` / HEVC or AV1 | Evaluate with the same MP4/MOV reader. Enable individual codecs only after representative fixtures, timing, color and platform checks. No blanket HDR or MOV support claims. |
| `.webm` / VP8, VP9 or AV1; `.mkv` / verified combinations | Second container family. Aim to cover the variants observed in actual ComfyUI outputs; test WebM/AV1 explicitly. Do not imply every MKV stream works. |
| `.gif`, `.webp`, numbered PNGs | Already supported fallbacks; check for regressions. Use PNGs rather than GIF when still-pixel fidelity matters. |

Use extensions for the file picker; sniff the actual container and track codec before choosing a decoder. Distinguish a valid but unsupported codec from a corrupt file and an over-budget clip. Never silently return only the first frame of an unsupported video. Treat variable-frame-rate timing, alpha, HDR, and rotation metadata as explicit compatibility cases; preserve what the implementation can represent, and disclose, defer, or reject unsupported cases rather than silently misrepresenting them.

## Recommendations

1. **Do the existing-workflow baseline.** Take a few short, permitted or synthetic turntable clips, convert one to numbered PNGs outside the product, and import at source rate. Test whether picking front, three-quarter, and side views actually saves time over repeated still prompts, while preserving markings and shape. Keep the exact provider/container/codec/bit-depth/frame timing for any clip that becomes a fixture; do not store personal or proprietary inputs in the evidence corpus.
2. **Build the import-first path.** Reuse the current video-layer import and Timeline. Establish one narrow shared Rust dependency slice and decode MP4/H.264 first, away from the UI thread, before adding verified MOV/WebM/MKV pairs. Insert as a single undoable edit only after successful decode; cancel or fail without modifying the document. Measure opening time, peak memory, and scrub responsiveness before setting user limits. Eager decode is the smaller first route for bounded clips; streaming/cache and persisted linked-media changes are alternatives only if the measurement rules it out.
3. **Make selection non-destructive.** For a fresh timeline, match the clip rate. For an existing timeline, don't silently retime the rest of the document; validate source-frame stepping or provide a clip-specific frame inspection path if document stepping misses frames. Propose **Keep Frame as Layer** to copy the selected video layer's displayed frame into an editable raster layer without flattening the whole document, changing the playhead, or removing the clip. Verify first/middle/last frames against a labeled oracle, color/range and frame order, cancellation and resource limits, undo, `.pcraft` round-trip, and preservation of existing still/GIF workflows. Keep import and frame selection drivable by existing command surfaces.
4. **Defer generation until import earns its place.** A one-preset local ComfyUI workflow (e.g. [Wan 2.2 5B image-to-video](https://docs.comfy.org/tutorials/video/wan/wan2_2), checked by web fetch and targeted static fetch on 2026-11-29) is a later alternative to ArtCraft/OmniGen integration. Ordered decoded frames are another delivery option; they would not replace the requested import of existing clips. Compare quality, time to usable still, local hardware needs, and cloud cost only when that work is in scope.

**If left alone:** generated MP4/MOV/WebM/MKV clips still need conversion before LayerShop can step through them, and keeping a single still still requires a workaround. No change to existing image UX is needed to complete this investigation.

## Relevant files

- `Cargo.toml` — evidence: current Craft dependency pins and no shared video dependency.
- `crates/doc/src/video.rs` — evidence: raster frame stack and fixed-rate timeline model.
- `crates/ui-egui/src/panels/timeline_ui.rs` — evidence: controls and export affordance.
- `crates/ui-egui/src/menu_catalog.rs` — evidence: footage and frame import menu entries.
- `crates/engine/src/cmd/timeline_cmds.rs` — evidence: timeline navigation commands.
- `crates/engine/src/cmd/video_cmds.rs` — evidence: media dispatch, storage budget, frame mapping, insertion, rasterize, and export.
- `crates/engine/src/ai_cmds.rs` — evidence: generated GIF handoff to video-layer insertion.
- `crates/format/src/convert.rs` — evidence: native save/load mapping.
- `crates/aigen/src/comfy.rs` — evidence: ComfyUI image result contract.
- `crates/aigen/src/run.rs` — evidence: ComfyUI polling and output retrieval.
- `docs/ai-generation.md` — evidence: current GIF generation and save behavior.
- `.harness/Docs/investigation/layershop-video-import-investigation.md` — artifact: this report.
