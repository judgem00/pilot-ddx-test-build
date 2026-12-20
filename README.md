# Pilot DDX test build (Himpq/Pilot issue #66)

Patched `pilot_video_modes.so` for Sony ILCE-6700 FW 2.00, based on the
official **video-modes v0.1.5** release binary (sha256
`71158648ca2901c2...` see release SHA256SUMS).

Change: six instructions in `build_bank()` neutralised so the OpenGate DDX
rebuild accepts per-camera calibration instead of reference-unit constants
(geom `expected[]` compare + absolute span sanity limits). All self-
consistency checks (fetch, transfer readback, stock_compare roundtrip,
prepared-buffer readback verify) are untouched.

- file: `pilot_video_modes.so`
- sha256: `b3cb62434fa2ffce51e078aba049b2698a3994325a51624cb6ac1d5509c0161c`

Install: replace `/pilot/pilot_video_modes.so` on the card, cold-boot the
camera. Verify the sha256 before use. Test artifact, use at your own risk.
