# FrameCompare v0.1.0

Read-only numerical comparison of explicitly matching images or frame-index aligned video clips. This is not aesthetic or VFX continuity approval.

## Quick start
Requires Python 3.10+, Pillow 10+ and FFmpeg/ffprobe on PATH (tested with FFmpeg 7.1.6; requires `-fps_mode`). From source:
```sh
python -m pip install Pillow
python -m framecompare still original.png rendered.png --output still.json --diff-maps still_maps
python -m framecompare clip original.mov composited.mov --output clip.json
python -m framecompare clip a.mov b.mov --stream-a 1 --output second_stream.json
```
New output path and optional new map directory must not exist; their parents must already exist. No source modifications or overwrite. No automatic image registration, resizing, rotation, crop, temporal alignment or editing.

Exit 0 means comparison succeeded, not necessarily identical. Exit 3 = HOLD, dimensions/number/time/duration/format alignment unsupported or mismatch; JSON contains a reason, no numerical comparison or maps. Exit 2 = operational failure, invalid inputs, decoder or output error. A failed write may leave a new partial output or map directory; original and existing files are never overwritten.

## Measurement
Pixels are counted as changed if one or more RGBA channels differs in an objectively decoded 8-bit comparison. Per-frame and aggregate results include total/changed pixel count, changed percentage, maximum absolute channel difference (0–255), and mean absolute difference across all pixels and four channels. Optional PNG map is grayscale maximum channel difference at each pixel. The alpha channel and RGB underneath transparency are included. Map pixel 0 = exact equality in all compared decoded samples, 255 = maximum. A low difference can still be visually important and a large difference can be creatively intended.

Pillow loads a single still without applying ICC profiles or EXIF orientation. Common RGB/RGBA/grayscale/palette modes supported; known high-bit-depth PNG/TIFF and non-supported modes are held. Pillow may quantize other formats internally. FFmpeg decodes clips into RGBA8 without auto-rotation or resampling. FFmpeg color conversion defaults and decoder output affect results; HDR, non-RGB, >8-bit, transfer/color-space and alpha conversion can lose precision. This is not a color-managed or bit-exact encoded-file checker. Metadata is reported when available; identical decoded samples do not mean identical source bytes or source color encoding.

Clip comparison requires equal dimensions, decoded frame counts, exact rational relative best-effort timestamps (each first displayed frame = time zero) and exact per-frame durations, including final displayed frame. Outputs with different timebase rounding may conservatively HOLD. Unknown timing or variable source dimensions/color formats also HOLD. Absolute file timecodes, audio and events depicted are not verified. Correct correspondence is the caller's responsibility. Both sources must remain stable throughout comparison; before/after file metadata checks detect typical changes, not all possible adversarial modifications.

Raw RGBA frames are temporarily spooled to local disk (approximately 8 × width × height × frames bytes for both clips combined), and per-frame report records are held in memory; maps can consume additional disk. Large videos can require substantial time and storage. Temporary data is cleaned at normal process exit. Compare short corresponding shots rather than feature-length files if capacity is limited.

## Tests
```sh
python -m unittest discover -s tests -v
```
Includes exact metric tests, genuine synthetic PNGs and FFV1 clips, mismatches, no-overwrite, maps, and CLI entrypoint. Windows/Linux CI provided; hosted and physical hardware status must be checked independently. No license or public distribution selected.
