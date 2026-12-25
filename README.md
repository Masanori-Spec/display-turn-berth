# DisplayTurnBerth

[配布ZIPをダウンロード](./DisplayTurnBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Plan the smallest set of lossless orientation variants of a silent clip for different production tools.**

A video can store pixels sideways and still display upright because of a QuickTime display transformation. A tool that ignores metadata may see the stored raster instead. A separate output for every recipient can also waste lossless re-encodes. DisplayTurnBerth takes one inspected source QTRLE MOV and explicit consumer constraints, picks a finite optimal set of variants, and makes new MOVs with FFmpeg. It verifies the decoded pixels both with and without autorotation, timing, display matrix and streamcopy packet digests.

Main example: six declared delivery uses. Individually selecting the first preferred tag would require four distinct raster orientations and three physical encodes. The joint selection uses **two distinct outputs, one physical encode**, both with precisely the same displayed frames as the source. Metadata-blind delivery uses the already-upright stored raster with a zero display turn. Outputs are silent. No source overwrite, network, account or paid API.

## Quick start

Python 3.10+ core, installed FFmpeg / ffprobe with display_rotation support (tested 7.1.6), QTRLE, rawvideo. Pillow/ReportLab only for the tests and overview PDF.

    python3 display_turn.py examples/badge.spec.json plan.json
    python3 ffmpeg_bridge.py export examples/badge.mov examples/badge.spec.json plan.json delivered

Open the output directory. Its receipt.json maps use IDs to one of the output MOV files and lists packet/pixel hashes. The archived proof/badge/ contains the actual two MOVs.

To start from your own compatible source:

    python3 ffmpeg_bridge.py scan your-clip.mov scanned.json

Copy the scanned contract to an approved spec; edit the uses array only. Confirm each use's accepted stored raster sizes, metadata turns (ordered preference), physical turns and whether it reads stored pixels as if already upright. Do not edit the audited source record. Plan, review the candidate rejection reasons, and export. HOLD means a use has no feasible variant; no output directory is made. Export recomputes the plan and re-audits the source file, then verifies the staged deliverables. It refuses existing output paths.

All turns are degrees counter-clockwise: 0, 90, 180 or 270. Source turn q is the actual display matrix (identity if absent). Physical turn p rotates the decoded raster without resampling. Metadata tag t = (q−p) mod 360. Every output is correct in the tested metadata-aware path; for a raw-oriented use p=q and t=0. Width and height swap for p=90/270. Use IDs map to the same output file when possible; copy yourself if you need physical per-recipient duplicates.

Each use has:
- id: unique ASCII identifier
- tags: nonempty ordered list of accepted metadata turns, first is preferred
- sizes: nonempty list of allowed stored [width, height] pairs
- physical_turns: approved pixel-permutation choices
- raw_upright: boolean, require storage itself to equal the displayed orientation

Objective, lexicographic: (1) distinct nonzero physical turns, i.e. new QTRLE encodes, (2) all distinct outputs, including streamcopy orientation 0, (3) sum of tag preference ranks, (4) physical turn tuple in given use order. The "naive" receipt numbers use per-use first feasible preferred tag without cross-use sharing; not a market benchmark.

## Scope

Only one local single-video-stream silent .mov, QTRLE RGB24 or ARGB, 4..2048 dimensions both divisible by 4, at most 120 frames and 4,000,000 total pixel-frames, 64 MiB input cap. Square pixels or absent SAR (assume square), exact constant packet duration, zero start and one no-reordering packet per frame, no extra stream/packet side-data except an exact pure quarter-turn stream matrix. Reject nonquarter rotation, mirror, scale, shear, translation or perspective, explicit non-default transfer/primaries, non-square SAR and irregular timeline. Does not preserve arbitrary QuickTime edits/metadata/profile/comments, image/color appearance in all players or decoded representations using color conversion. Output is a new visual derivative, not a container-level backup. Retain source.

Only the zero physical turn uses streamcopy; nonzero turns encode QTRLE, not arbitrary original compressed data. Each output is decoded by the actual FFmpeg with and without autorotate and compared to source orientation and exact integer pixel permutation. ARGB includes all four stored bytes, including hidden RGB. No claiming support or compatibility for Premiere, Unity, iOS, arbitrary graphics pipelines or actual devices; consumer requirements are declared by user. Different container/codec/fps/PTS, audio, color management, mirrored matrices, general transform editing and high-resolution long movies are outside scope.

## Verification

    bash tests/verify_release.sh /absolute/path/to/new-proof-dir

See METHODS.md / VERIFICATION.md / Overview.pdf. Synthetic artwork only, MIT. FFmpeg is not bundled. This is separate from existing spatial pixel-aspect, aligned crop and silent overlap projects: the protected object is the display transform and per-use physical-versus-metadata orientation, not crop, scaling or timeline overlap.
