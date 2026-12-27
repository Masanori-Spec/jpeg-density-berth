# JpegDensityBerth

[配布ZIPをダウンロード](./JpegDensityBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: README.ja.md） · Primary sources（配布ZIP内: docs/SOURCES.md） · MIT

**Synchronize conflicting physical-density metadata in a JPEG without recompressing, resizing, or changing unrelated metadata.**

Actual native density and calculated print widths（配布ZIP内: examples/native-density-comparison.png）

A 300×150 JPEG with JFIF 72 ppi and Exif 300 ppi can have two different nominal print sizes. In the tested image, Pillow and GIMP report 72 ppi (4.1667×2.0833 inches) while ImageMagick reports 300 ppi (1×0.5 inches). JpegDensityBerth changes only the explicitly selected non-authoritative metadata fields. The compressed image and all other bytes remain identical.

## Use

Python 3.10+, standard library only; offline and no image decoder needed.

    python3 jpeg_density_berth.py audit examples/exif-300-source.jpg --authority exif
    python3 jpeg_density_berth.py apply examples/exif-300-source.jpg --authority exif --expect-sha256 <source_sha256-from-audit> --output separate.jpg --receipt separate.json
    python3 jpeg_density_berth.py restore separate.jpg separate.json --output original-copy.jpg

Select authority jfif or exif deliberately. The tool cannot infer the intended print size from pixel count. If Exif is authoritative, --jfif-unit keep (default) requires the exact density in the existing JFIF unit. --jfif-unit auto also considers switching between inches and centimeters when the existing unit cannot represent the exact value. With JFIF authority, the Exif unit stays intact. Equivalent existing physical densities yield byte-exact NOOP, not normalization of equivalent rationals. An unrepresentable value is HOLD (exit 2), no candidate or receipt written from a rejected plan. Apply requires source SHA-256 and fresh output and receipt paths.

## Exact synchronization

1 inch = 127/50 cm. JFIF stores integer densities 1–65535 and absolute unit 1 (inch) or 2 (cm). Exif IFD0 fields XResolution/YResolution store unsigned 32-bit numerator/denominator pairs, with unit 2 (inch) or 3 (cm). Both axes must be equal and positive in this square-pixel subset. Convert the source physical density to exact ppi, then to the other field's unit using rational arithmetic only.

Examples: Exif 118 pixels/cm is 7493/25 ppi (299.72). JFIF in inches cannot store that exactly: keep holds; auto can switch it to 118 pixels/cm. Exif 300/7 ppi does not fit either JFIF unit and is withheld. JFIF 300 ppi mapped into an existing Exif centimeters field becomes the exact rational 15000/127. No rounding. An explicitly equal physical density needs no change even with different encodings.

The accepted patch touches either the existing five-byte JFIF unit/density span, or two existing eight-byte Exif rational spans. Segment sizes, their offsets, authoritative bytes, Exif unit/padding, image SOF, quantization/Huffman tables, compressed scans including stuffed/restart bytes, ICC marker sequence, and all other bytes are held fixed. The report includes source/candidate SHA-256, exact original/selected ppi and print dimensions from stored SOF pixels, entropy digest/count, offsets/old/new bytes and unchanged exterior bytes.

Receipt stores only changed spans (before/after) and hashes. Restore validates candidate hash, permitted spans, original hash, and reproduces the original forward plan. Apply verifies inverse byte equality before creating files. Hashes are identity checks, not authenticated signatures. No original raster copies are placed in the receipt. Atomicity across two writes under disk failure is not promised. Keep the original.

## Supported subset / HOLD

- Single 8-bit baseline/progressive DCT JPEG (1 or 3 components, bounded 32 MiB, 4096 markers and 512 scans), JFIF first and exactly one JFIF APP0 and one Exif APP1 before scans. JFIF 1.00–1.02, valid embedded raw JFIF thumbnail length. Both absolute square densities nonzero. No relative-unit/axis-aspect inference.
- Strict classic TIFF Exif II/MM, existing three IFD0 fields with correct types/counts; no field insertion. Known root fields and a narrow allowlist of ExifIFD and interoperability IFD fields/pointers, disjoint bounded value spans, no cycles, duplicate tags or offsets. Main dimension tags if present must agree with SOF; orientation if present must be 1. MakerNote, GPS, unknown tags, IFD1/thumbnail chains, opaque offsets, overlaps and invalid rationals HOLD.
- APP1 XMP, APP13 Photoshop, MPF, other unknown APP metadata/signature manifests, competing density carriers, late metadata, additional frames/trailing bytes or unknown JPEG marker types HOLD. Recognized complete ICC APP2 sequence, Adobe APP14, COM and valid JFIF thumbnail are retained without reinterpretation. ICC content is not generally validated. This is a bounded marker/IFD parser and exact patcher, not a JPEG decoder, comprehensive Exif validator, signature rewriter, PDF tool, physical printing service, color transform or resampler.
- Native app preference and float formatting are version-specific. The CLI does not contact an external program or decode user input. Test apps only read independently generated synthetic examples.

## Verification

- 812 independent cases (800 seeded + 12 fixed); 494 READY, 95 NOOP, 223 nonrepresentable HOLD. Independent integer-pair unit oracle, TIFF writer in both endians, full candidate bytes from separate writer, byte-exact inverse, actual Pillow decoder. 694,261 source bytes restored; 687,930 outside-patch bytes, 257,429 compressed entropy bytes over 2,598 scans kept; 371,321 decoded pixel bytes compared. Progressive, restarted scans (actual restart markers in fixed case), grayscale, nested Exif/Interop and raw JFIF thumbnail cases included. 36 structural HOLD cases, 10 receipt refusals, 27 CLI checks.
- Pillow 13 and ImageMagick 7.1.1-43 Q16: all 10 accepted native cases PASS, including same-unit, exact cross-unit, explicit unit switch, and byte-exact no-op. 42 files read in each app (10×4 variants plus two withheld source cases). Source effective density differs in 10/12 scenarios (including both withheld cases); in all 10 accepted candidates the two readers agree with selected density. The two withheld cases are not claimed fixed. Decoded pixel byte hashes are stable within each app for accepted source/candidate/independent reference/restored, 1,342,248 observed pixel bytes across Pillow and ImageMagick. Their native effective density values compare to the exact model with relative 1e-9 / absolute 1e-7 ppi tolerance.
- GIMP 3.0.4 headless native image resolution: 42 actual file loads; 10/10 accepted scenarios agree with the selected density after synchronization, original/restored read original JFIF. Print width/height calculated from actual reported ppi and pixel dimensions, not physical printing.
- Additional independently generated standard sRGB ICC example: 588 profile bytes, two APP2 markers totaling 624 bytes, retained exactly and reassembled identically by actual Pillow; inverse equals source. Missing, duplicate and inconsistent-count ICC segments withheld (three additional guards).
- Primary references and existing work（配布ZIP内: docs/SOURCES.md）. PressGauge audits printing/PDF placement, whereas this tool patches the single JPEG itself. No novelty or market demand claim.

## Replay

    sh tests/verify_release.sh replay

Uses installed Pillow 13, ImageMagick Q16 7.1.1-43, and GIMP 3.0.4 only for testing. A fresh simple folder name is required. All source/candidate/reference/restored files, native evidence, ICC and figure are regenerated, and every byte is compared. Different native versions may report/encode differently. All images are synthetic; no third-party assets/executables bundled.
