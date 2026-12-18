# Handoff — fork OpenJPEG, branch `more_fixes`

> This file is the reference for the state of the work on the
> `mircomir/openjpeg` fork. Update it on every change applied (fixes,
> version, changelog, user decisions).

**Last updated:** 2026-12-18

## Objective

Prepare the **OpenJPEG 2.6.2** release on branch `more_fixes`,
starting from the released 2.6.1 line (tag `2.6.1` at `25ed05a1`),
adding the open upstream security fixes (one at a time, per user
decision) and documenting everything in `NEWS.md` / `CHANGELOG.md`.

## Repository references

- Fork (remote `origin`): `https://github.com/mircomir/openjpeg`
- Upstream (remote `upstream`): `https://github.com/uclouvain/openjpeg`
- **Fork ↔ upstream sync point:** commit `8314119b` (merge of upstream PR
  #1666, Sep 5, 2026) = upstream master HEAD as of 2026-12-15.
  **Nothing has been merged upstream beyond the fork base**: all new fixes
  are open PRs (72 open as of 2026-12-15).
- **Fork release tags:** `2.6.0` → `bdc11ff1`, `2.6.1` → `25ed05a1`
  (lightweight tags, **no** `v` prefix — fork convention since 2.6.0).
  The 2.6.1 tag does NOT include #1682/#1702/#1703 (committed later):
  those are 2.6.2 content.
- Version: `2.6.2` (`CMakeLists.txt` lines 27–29); SOVERSION stays
  `8` (no public header / ABI change in 2.6.2; it was bumped
  `7` → `8` for 2.6.1, see API/ABI audit below). The installed
  include folder is `include/openjpeg-2.6`
  (`OPENJPEG_INSTALL_SUBDIR`, CMakeLists.txt:112).

## Version bump — done and COMMITTED

Commit `4a6575c8` "Prepare for OpenJPEG v2.6.1 release":
- `CMakeLists.txt`: version 2.6.1 + `# 2.6.1 | 7` line in the SOVERSION table
- `appveyor.yml`: `version: 2.6.1.{build}`
- `NEWS.md`: `## OpenJPEG 2.6.1 (Dec 2026)` section
- `CHANGELOG.md`: `## [v2.6.1] (2026-12-15)` entry (link to the fork,
  "Merged pull requests" style)

2.6.2 bump (2026-12-18, commit hash recorded in "Git status"):
- `CMakeLists.txt`: version 2.6.2 + `# 2.6.2 | 8` line in the SOVERSION
  table (SOVERSION unchanged: no public header / ABI change)
- `appveyor.yml`: `version: 2.6.2.{build}`
- `NEWS.md`: new `## OpenJPEG 2.6.2 (Dec 2026)` section; the #1682 /
  #1702 / #1703 entries moved out of the 2.6.1 section (they are not
  in the `2.6.1` tag, so the 2.6.1 section now matches the tag)
- `CHANGELOG.md`: new `## [v2.6.2] (2026-12-18)` entry; same entries
  moved out of the v2.6.1 section

## Security fixes included in 2.6.1 — COMMITTED (already in the fork pre-2.6.1)

| Commit | Source | Fixes |
|---|---|---|
| `bdc11ff1` | fork PR #3 (backport of upstream PRs) | 7 fixes: tcd OOB read in `opj_tcd_get_decoded_tile_size` (#1640); t2/tcd precinct OOB + NULL tag-tree (#1661); tcd `cw*ch` overflow in `opj_tcd_init_tile` (#1662, revised in 64 bit); dwt heap overflow on zero-row resolution (#1674, with test); tcd slack code-block termination (#1649); color heap overflow ICC YCbCr 8-bit (#1651); stack overflow in `-OutFor` compress/decompress (#1664/#1665, with test) |
| `91d08b11` | upstream PR #1621 | heap buffer overflow in `opj_j2k_read_sod` |
| `839936aa` | upstream PR #1628 | integer overflow in `opj_pi_initialise_encode()` (insufficient allocation) |
| `91966314` | upstream PR #1666 | MCO: `m_dc_level_shift` not reset with zero stages |

Other post-2.5.4 commits in the fork (not security): EXIF/XMP Photoshop
(`fddf0be6`, = upstream PR #1676 still open), image resolution boxes
(`83dd3232`, = upstream PR #1675 still open), NEON IDWT, Windows ARM64,
tile-part interleaved (#1644), warning fixes, CMake ≥ 3.10, pkgconfig fix.

## Fixes APPLIED in this session — COMMITTED

All three fixes below (#1703, #1702, #1682) were committed after the
`2.6.1` tag (`25ed05a1`) and are part of the **2.6.2** release line;
their NEWS/CHANGELOG entries live in the 2.6.2 sections.

### upstream PR #1703 — reference grid of `pgxtoimage()` with offset/subsampling (`opj_compress`)
Non-security fix (CLI tool correctness), applied 2026-12-18 on
`more_fixes` **with the upstream unit test**. Commit `bcc8f2ba`.
**User decision: apply (with the PR's test)** after the security
verification below. Changelog updated
("Bug fixes" section — it is not a security fix).
- Bug: `pgxtoimage()` (`src/bin/jp2/convert.c`) did not honour `-d`
  (image offset) / `-s` (subsampling) like the other input formats:
  `image->y0` was copied from `x0` (typo), `x1/y1` were the
  offset-inflated component sizes instead of reference-grid
  coordinates, and the component was sized
  `x0+(w-1)*dx+1 × y0+(h-1)*dy+1` instead of the file size `w×h`
  (with `-d 100000,100000` a ~4 GB allocation → OOM).
- Fix (exact upstream patch, 2 hunks in `convert.c` + self-contained
  test `tests/test_pgx_image_offset.c`, CMakeLists adapted to the
  fork's test list): component size = file size; `x0/y0` = offsets;
  `x1/y1 = offset + (size-1)*subsample + 1` — the same convention
  as the pnm/raw/tga readers.
- Security review of the fix (2026-12-18): the component buffer is
  exactly `w×h` (the reader loop writes exactly `w*h` samples;
  `opj_image_create` allocates with an overflow guard,
  `image.c:70-75`) — strictly smaller than before, so no new OOB is
  possible; the grid arithmetic is the same uint32 expression already
  present in the pnm/tga readers (no new overflow class); a wrapped
  `x1` from extreme CLI values is rejected by the encoder validation
  ("Tile X coordinates are not supported") — clean error, no memory
  access. The input vector is a CLI argument, not file content.
- Verification (2026-12-18, out-of-repo temp tree): ASan+UBSan Debug
  builds, baseline (branch) vs patched (branch + #1703). Upstream
  test `test_pgx_image_offset` (4 `-d`/`-s` cases): baseline FAILS
  with the documented symptoms (y0=x0 typo; components 4×8 / 9×3 /
  11×11 instead of 4×3), patched PASSES. End-to-end `opj_compress`
  on a 64×48 PGX, 7 cases (default; `-d 5,7`; `-s 2,2`;
  `-d 12,3 -s 2,1`; negative offset; max-int offset; `x1` wrap):
  **0 sanitizer findings in the patched build on all cases**; the two
  extreme cases are rejected cleanly. Default case: J2K outputs
  bit-identical between the two builds (common path unchanged). The
  baseline instead raises an ASan error on the x1-wrap case
  ("requested allocation size … exceeds maximum supported size") — a
  wrapped ~1.8 EB allocation from the old offset-inflated component
  size: the fix also removes that pre-existing OOM-class hazard.

### upstream PR #1702 — keep earlier layers of truncated code-blocks (`opj_t2_read_packet_data`)
Non-security fix (partial-decode quality). Commit `b29355a8`
(on `more_fixes`, 2026-12-18). **User decision: apply without test**
(upstream includes none; dynamic verification below is the regression
record). Changelog updated ("Bug fixes" section — it is not a
security fix).
- Behavior: in non-strict mode (`-allow-partial`), cblocks whose
  current-layer data is cut off by the end of the codestream now keep
  the data of their earlier complete layers instead of being marked
  `corrupted + numchunks = 0` (→ decoded blank). 2 hunks in
  `t2.c`: the `partial_buffer || corrupted` check is split (corrupted
  cblocks are still discarded; partial-buffer cblocks just skip the
  layer), and the truncation handler no longer wipes the cblk — with a
  `--numsegs` rollback when the segment opened for the current layer
  holds no passes yet, so `real_num_segs`/`real_num_passes` stay
  consistent with the recorded chunks.
- Review: static analysis confirmed the rollback cannot underflow
  (a `numpasses == 0` segment only exists right after being opened,
  hence `numsegs >= 1`), the `continue` path leaves `real_num_segs`
  valid (set by the previous packet's call), strict-mode path is
  untouched, and complete codestreams are unaffected.
- Verification (2026-12-18, out-of-repo temp tree): ASan+UBSan Debug
  builds, baseline (branch) vs patched (branch + #1702), corpus of
  274 truncated J2Ks (11-comp 1-layer + 3-comp 3-layer bases, cuts
  every 4 bytes + fine tail sweep), decoded with `-allow-partial`:
  **0 sanitizer findings in both builds**. Full inputs: outputs
  bit-identical between builds. Path exercised: on a 62%-truncated
  3-layer J2K the outputs differ in all 4096 pixels exactly as
  documented — baseline decodes the wiped cblocks to the flat DC
  field (0x80), patched build keeps the earlier layers' data
  (original ramp pattern recovered).

### upstream PR #1682 — stack/heap buffer overflow in `imagetopgx()` (`opj_decompress`)
Commit `390f7e50` (on `more_fixes`, 2026-12-18). **User decision:
apply the exact upstream fix** (after local reproduction, see
below). Changelog updated. No regression test (upstream includes
none; the bug is CLI-tool-only and the dynamic verification below
is the regression record).
- Bug: `imagetopgx()` (`src/bin/jp2/convert.c`) sizes the component
  suffix for a 1-digit index (`total = dotpos + 1 + 1 + 4`) but
  writes it with `sprintf(name + dotpos, "_%u.pgx", compno)`. A valid
  J2K with ≥10 components (SIZ nc up to 255) writes 2–3 digits →
  out-of-bounds write into the `bname[256]` stack buffer (output
  path ≤254 chars) or the `malloc(total + 1)` heap allocation (≥255).
  The old code also had a potential `size_t` underflow when
  `strlen(outfile) < 4` (unreachable via the CLI, which only passes
  `*.pgx`). **Security bug, CLI tool only** (not the library); low
  practical severity: needs a 10+-component image AND a ≥253-char PGX
  output path from the caller (`-o` / `-ImgDir -OutFor pgx`); the PR
  author found no upload-to-exploit path in downstream applications.
  The PR is still WIP/draft upstream.
- Fix (exact upstream patch, 1 hunk + 4 renames in `convert.c`):
  pre-format the suffix with `snprintf()`, compute the exact
  prefix+suffix+NUL size, choose stack buffer vs heap allocation from
  that size, reject over-long names with an error.
- Verification (2026-12-18, out-of-repo temp tree):
  - Static: `src/bin/jp2/convert.c` is **byte-identical** to upstream
    `8314119b` (our sync point) — the exact revision the PR author
    tested with ASan on macOS (stack overflows at path lengths
    253–254, heap overflows at 255–260, clean after the fix);
    overflow arithmetic confirmed (path 254 → 258-byte string in a
    256-byte stack buffer; path 256 → 260-byte string in a
    259-byte heap allocation, at compno=10).
  - Dynamic: 11-component 16×16 8-bit J2K (600 B) generated with
    `opj_compress -F 16,16,11,8,u -n 5` from a 2816-byte RAW input.
    **Heap case reproduced unpatched** (256-char PGX path, plain
    Debug build + Windows PageHeap): CRT "HEAP CORRUPTION DETECTED
    ... wrote to memory after end of heap buffer" in
    `opj_decompress`. **Patched build, same command: clean** — all 11
    PGX files generated, byte-identical (SHA-256) to the unpatched
    output on a short path (the fix changes no data).
  - Stack case (253–254-char path) NOT caught locally by MSVC ASan
    nor Clang ASan (`clang-cl`): a control test showed both miss
    uninstrumented CRT `sprintf` writes into undetectable stack
    regions (the MSVC ASan interceptor catches `memcpy` OOB reads,
    not `sprintf` writes); covered by the static analysis above +
    the author's macOS ASan report on the byte-identical code.

### upstream PR #1699 — division by zero in `opj_tcd_get_decoded_tile_size()`
Commit `16215fc3`. **User decision:** confirmed correct, keep it.
Changelog updated.
Changes:
- `src/lib/openjp2/tcd.c:1456`: `if (h > 0 && UINT_MAX / w < h)` →
  `if (w > 0 && h > 0 && UINT_MAX / w < h)` (w=0 with a subsampled
  component + odd offset → division by zero/UB)
- `tests/unit/CMakeLists.txt`: added `test_tcd_zero_width_tile`
- `tests/unit/test_tcd_zero_width_tile.c`: NEW, 3 cases (w=0, 2-component
  4:2:2 odd offset, h=0) — hardcoded in-memory J2K stream, no file
- `NEWS.md` + `CHANGELOG.md`: entries in the 2.6.1 section

### upstream PR #1693 — heap-buffer-overflow in `opj_j2k_get_tile_data()`
Commit `ad3b9cd7`. **User decision:** apply without a regression test (the
upstream PR includes none). Changelog updated. The bug was verified
dynamically (ASan) before applying (repro details below).
- Bug: `opj_get_tile_dimensions()` (`src/lib/openjp2/j2k.c:12889`) uses
  `ceildiv(x1 - x0, dx)` for `l_image_width`, but the actual buffer width
  (computed by the same file at `j2k.c:12502-12509` for `comp->w`) is
  `ceildiv(x1, dx) - ceildiv(x0, dx)`. With `x0 % dx != 0` the stride is one
  sample too wide → OOB read in the copy loop. Reachable by re-encoding a
  decoded image with `XOsiz` not a multiple of the component subsampling
  and ≥ 2 tiles. Read (not write).
- Fix (exact upstream patch, 2 lines at `j2k.c:12889`):
  ```c
  *l_image_width = opj_uint_ceildiv(l_image->x1, l_img_comp->dx) -
                   opj_uint_ceildiv(l_image->x0, l_img_comp->dx);
  ```
- Verification:
  - Static: fork context identical to the upstream diff; the new formula
    matches the real allocation; no change when `x0 % dx == 0`.
  - Dynamic (ASan, MSVC, out-of-repo temp tree in a machine-local
    temp directory, kept for
    re-runs): the repro builds an `opj_image_t` exactly as the decoder
    would produce it — image `x0 = 2, x1 = 24, y0 = 0, y1 = 24`, one
    component `dx = dy = 3`, `w = 7, h = 8` (224-byte `OPJ_INT32` buffer),
    tile grid 19×12 (2×2 tiles), then encodes.
    - Unpatched: ASan `heap-buffer-overflow ... READ of size 4` at exactly
      the end of the user buffer; frame #0 `opj_j2k_get_tile_data`
      (`j2k.c:12936`), frame #1 `opj_j2k_encode` (`j2k.c:12741`).
    - Patched (exact upstream fix): clean run, all 4 tiles encoded, no ASan
      report.
  - Note: in this 2.5.x codebase the encoder tcd rejects images with
    `x0 < 0` (`tcd.c:840`, unsigned `max`), so the repro uses a positive
    `x0 = 2` that is not a multiple of `dx`; the bug manifests for any
    `x0 % dx != 0` geometry (e.g. a decoded codestream with
    `XOsiz = 2, XRsiz = 3`).
- Upstream includes no test; per the user decision, none was added.

## Fixes evaluated but NOT applied

- **upstream PR #1667** (Sep 6, AetherAi4) — ICC YCbCr: select
  `TYPE_YCbCr_8`/`TYPE_RGB_8` when `prec <= 8` in
  `color_apply_icc_profile()`. **Already covered by the fork**: the #1651
  backport (commit `bdc11ff1`) contains the identical `prec <= 8` type
  selection at `color.c:574-580` (with an explanatory comment).
  **User decision: skip (2026-12-15)** — duplicate.
- **upstream PR #1653** (Jul 7, steps-re) — bound the `-OutFor` argument
  in `opj_compress.c` before `sprintf`. **Already covered by the fork**:
  the #1664/#1665 backport (commit `bdc11ff1`) rejects overlong arguments
  (`opj_compress.c:712-715`) and uses `snprintf` (equivalent protection,
  different approach). **User decision: skip (2026-12-15)** — duplicate.
- **upstream PR #1690** (Dec 2, takerusaito4187) — clamp
  `minimum_num_resolutions` to 1 when `numresolutions == m_reduce`
  (`tcd.c` `opj_tcd_init_tile()`; prevents the OOB read in
  `opj_tcd_get_decoded_tile_size()` / SEGV in `opj_tcd_decode_tile()`
  reachable via `opj_set_decoded_resolution_factor()` + crafted JP2).
  **Already covered by the fork**: the #1640 backport (commit `bdc11ff1`)
  contains the identical one-line `<=` clamp (+ comment) at `tcd.c:881`;
  verified with `git blame` (v2.5.4 base had the buggy `<`).
  **User decision: skip (2026-12-15)** — duplicate.
- **upstream PR #1695** (Dec 10, piyush295) — integer overflow in
  `opj_get_encoding_packet_count()` (`pi.c:1600`, unguarded 4-way
  multiplication) → undersized `p_packet_size` allocation. Static analysis
  (2026-12-15): the buggy return exists verbatim in the fork; both call
  sites are encoder-side only (`j2k.c:3499` PLT reserved bytes,
  `t2.c:321` allocation with NULL check), so the PR's "crafted file"
  vector does not apply to the decode path of this codebase — the factors
  come from encoder API parameters. The fix (3 guarded multiplications,
  same pattern as backported #1628) applies cleanly.
  **User instruction: move on to the next PR without a decision
  (2026-12-15)** — not applied; can be revisited.
- **upstream PR #1624 / #1616** (CVE-2023-39327) — reject
  zero-progress packet headers in `opj_t2_decode_packets()`. Analysis
  + verification (2026-12-15): **DoS only** (CWE-835, no memory
  corruption) — a crafted J2K (the PR's embedded minimal codestream,
  `Scod=0x03`, no EPH) makes the PI loop spin over its full
  (craftable, large) packet count: `opj_t2_read_packet_header()`'s
  `!l_present` path returns `OPJ_TRUE` with 0 bytes consumed
  (`t2.c:1198-1200`), so the loop makes no progress. The loop exists
  verbatim in the fork (`t2.c:458`); confirmed dynamically
  (ASan+Debug): 240+ s of decode with no progress, killed. The fork
  already contains the v2.5.3 partial mitigation (#1547, "EPH markers
  are required", `t2.c:1173`/`1363`), which covers only the
  with-EPH PoC. #1624 is the root-cause fix (a headers-exhausted flag
  + `resno_decoded` finalization) with a self-contained unit test
  (`tests/unit/testissue1472_noeph.c`; the openjpeg-data fixture
  part auto-skips when the data root is absent); all PR contexts
  match the fork exactly. #1616 is the alternative: a 100k-iteration
  cap, no test. The fix was NOT applied and the patched run was not
  executed (only the unpatched hang was verified). Debian reference
  (2026-12-15): the same CVE is `vulnerable / postponed (Minor
  issue, revisit when fixed upstream)` on all Debian releases;
  upstream master is still affected (both PRs open).
  **User decision: skip, mark for future re-verification
  (2026-12-15)** — revisit if upstream merges #1624 or Debian ships a
  fix.
- **upstream PR #1131** (robbiejones96, Aug 2018) — buffer overflow
  in the `-OutFor` argument handling in 4 CLI tools (jp2 + jpwl
  compress/decompress, unguarded `sprintf(outformat[50], ".%s", ...)`).
  **Decision: skip (2026-12-15)** — already covered / N/A: the two
  jp2 tools are fixed in the fork by the #1664/#1665 backports (the
  guard rejects overlong arguments with an error, better than #1131's
  sentinel value); the two jpwl files no longer exist (JPWL removed
  from the codebase, commit `85a87cd5`).
- **upstream PR #1442** (pauldreik, Aug 2022) — "demonstrate
  undefined behaviour in opj_decompress". **Decision: skip
  (2026-12-15)** — not a fix: it only adds asserts and comments to
  document UB found by fuzzing (color.c prec shift, ht_dec.c NULL
  memcpy, tcd.c pointer arithmetic), plus AFL fuzzing build scripts
  and a binary crash corpus. Nothing to backport as a security fix.
- **upstream PR #1219** (jarrelscy, Nov 2019) — j2k.c/t2.c changes to
  decode truncated JP2 files (turns the "tile part length
  inconsistent" / "segment too long" hard errors into tolerant
  clamping to the remaining bytes). **Decision: skip (2026-12-15)** —
  robustness/feature, not security (same territory as #1702, already
  rejected as not a security fix); patch quality is low (commented-out
  error paths, 7 years old, never merged upstream).
- **upstream PR #1171** (szukw000, Nov 2018) — gcc-8.2.0 warnings:
  possible buffer overflow in the CLI tools' `get_next_file()` path
  building. **Decision: skip (2026-12-15)** — already covered: the
  fork's `get_next_file()` in all three tools already checks
  `strlen(dirpath) + 1 + strlen(filename) + 1 > sizeof(infilename)`
  before building the path (`opj_compress.c:573`,
  `opj_decompress.c:491`, `opj_dump.c:238`). The rest of the PR is
  warning cleanup, including questionable `strncpy→memcpy`
  changes.

## Upstream fixes NOT yet reviewed (to examine one by one)

Full rescan of ALL open upstream PRs: **75 (2026-12-18)**; previous
rescan: 73 (2026-12-15). Upstream master is still at `8314119b`
(0 new commits since the sync point) — nothing new merged upstream.

New since 2026-12-15: #1706, #1707 (Dec 17, OSS-Fuzz fuzzer targets —
verified to touch `tests/fuzzers/` only: same category as
#1645/#1639/#1615, skipped unless requested).

Core library (security-relevant): **queue exhausted** — all candidates
evaluated: #1699/#1693/#1657/#1682/#1702 applied (see "Fixes APPLIED
in this session"); #1667/#1653/#1690 skipped as duplicates;
#1624/#1616 (CVE-2023-39327) skipped, marked for future re-
verification; #1695 deferred without a decision (encoder-side only);
#1131/#1442/#1219/#1171 skipped (see "Fixes evaluated but NOT
applied").

Test infrastructure (not fixes — skip unless requested):
- #1645 (opj_compress_fuzzer), #1639 (fuzz_jp2_metadata), #1615
  (fuzzer suite for OSS-Fuzz coverage), #1706 + #1707 (new OSS-Fuzz
  fuzzer targets: compression process, tile decoding — Dec 17)

Remaining open PRs (non-security: build/CI/features, or old/peripheral
— skipped unless requested): #1646, #1554, #1584, #1523, #1458,
#1434, #1425, #1251, #1242, #1245, #1212, #1176, #1156, #1153, #1142,
#1110, #1097, #1051, #1034, #881, #874, #772, #756, #741 (JPIP),
#714, #692 (JPIP), #582, #527, #526, #525.

Security (JPIP tool only) — **skipped as a group (user decision,
2026-12-15)**: `BUILD_JPIP` is OFF by default
(`CMakeLists.txt:234`) and the JPIP tool is never built in the fork
(appveyor.yml has no JPIP target), so these fixes affect code that is not
compiled. Revisit only if the JPIP tool is ever enabled:
- **#1697** (Dec 11) — `parse_JPIPstream()`: OOB read on truncated streams
- **#1694** (Dec 8) — stack buffer overflow in `get_fieldparam`/`parse_metareq`
- **#1692** (Dec 3) — JPIP SIZ component-count validation
- **#1687** (Nov 24) — `openjpip`: bound `receive_line()` to the caller buffer
- **#1681** (Nov 4) — JPIP: integer overflow in `gene_faixbox()`
- **#1680** (Nov 4) — JPIP: reject remote URL in `target` (SSRF)
- **#1679** (Oct 19) — OOM in `opj_j2k_update_image_data()`
- **#1663** (Aug 20) — `openjpip`: bound parsing of truncated VBAS
- **#1656** (Jul 9) — `openjpip`: bound query-field copies in the parser

Non-security (optional assessment):
- ~~#1703~~ (Dec 14) pgxtoimage reference grid with
  offset/subsampling — **applied 2026-12-18 with the upstream test**
  (see "Fixes APPLIED in this session"); security of the fix verified
  (no new issues; removes a pre-existing wrapped-allocation OOM hazard)
- #1698 (Dec 11) SSE2 path `dc_level_shift_decode` irreversible (perf)
- #1696 (Dec 10) HTJ2K decode with placeholder passes
- ~~#1682~~ (Nov 9, WIP) PGX filename sizing — **reclassified
  2026-12-18: it IS a security bug (stack + heap overflow in the CLI
  tool `opj_decompress`, `imagetopgx()`)**, now tracked under "Fixes
  evaluated but NOT applied"
- #1677 (Oct 17) macOS: CLI library lookup after relocation
- #1672 (Oct 4) `opj_decompress`: `-keep-colorspace` + planar RAW/YUV
- #1691 (Dec 2) INSTALL.md openSUSE (doc)

## Overlaps to check (upstream PRs duplicating backports already done)

- ~~**#1690** vs the #1640 backport~~ — **resolved (2026-12-15)**: the
  #1640 backport (`bdc11ff1`) already contains the exact one-line fix;
  #1690 skipped as a duplicate.
- ~~**#1667** vs the #1651 backport~~ — **resolved (2026-12-15)**: the
  #1651 backport already contains the identical fix; #1667 skipped.
- ~~**#1653** vs the #1664/#1665 backport~~ — **resolved (2026-12-15)**:
  the backport already bounds the argument; #1653 skipped.
- **#1657** (Jul 12, nico) — zero-width resolution levels in the DWT H
  pass: **not covered** by the #1674 backport (which fixed zero rows).
  Dynamically verified (2026-12-15, ASan + Debug): 119x53 image, 5
  resolution levels, tile 117x53 (rightmost tile 2 px wide → 3
  zero-width levels). Unpatched: lossless encode corrupts the output
  (decode differs on 56 pixels, first at (117,0) — the PR reports
  corrupted cols 117-118); lossy (9/7) encode aborts on
  `assert(dn + sn > 1)` (`dwt.c:1269`). Patched (exact upstream 2-line
  fix): both paths clean, lossless decode matches the original.
  **Applied (2026-12-15, user decision: apply without regression
  test)** — upstream provides no test; the dynamic verification above
  is the regression record.

## Working process (agreed with the user)

1. Review security fixes **one at a time** (diff + analysis + applicability
   to the fork).
2. The user decides for each fix whether to apply it; **apply nothing
   without an explicit decision**.
3. For each applied fix: update the current release entries in `NEWS.md` and
   `CHANGELOG.md` (styles: "Security fixes" / "Merged pull requests", link
   to the upstream PR with the author).
4. Keep this handoff updated.
5. Commit on the current release branch (`more_fixes`; the user decides when).
6. Links between Markdown files must be **relative** (e.g.
   `[NEWS](NEWS.md)`), never absolute GitHub URLs pinned to a branch —
   the repo is browsed on several branches and release tags, so a
   branch-pinned link would point at the wrong revision. Applied to
   `README.md`, `NEWS.md`, `AUTHORS.md`, `CHANGELOG.md` (2026-12-15);
   rule recorded in `AGENTS.md`.

## Git status (as of 2026-12-18)

- Branch: `more_fixes` — the released 2.6.1 line (`25ed05a1`
  "OpenJPEG 2.6.1 release line (#4)", tagged `2.6.1`, no `v` prefix)
  plus, on top of it, the 2.6.2 content: `390f7e50` (fix #1682 +
  NEWS/CHANGELOG/handoff), `b29355a8` (fix #1702 +
  NEWS/CHANGELOG/handoff), `bcc8f2ba` (fix #1703 + upstream test +
  NEWS/CHANGELOG/handoff), doc commits, and `ad00f35d` (2.6.2 version
  bump + NEWS/CHANGELOG/handoff).
- Working tree: clean.
- Remaining release steps (user): tag `2.6.2` on the release line
  (no `v` prefix, per fork convention; `2.6.1` is already tagged at
  `25ed05a1`, `2.6.0` at `bdc11ff1`).

## API/ABI audit against v2.5.4 (2026-12-15)

User asked to check whether 2.6.1 breaks the API/ABI vs the official
v2.5.4 (note: the whole official v2.5.4 → upstream master range does
NOT touch `openjpeg.h` — verified empty diff — so the entire delta
comes from the fork's own commits). Findings:
- Only installed public header: `openjpeg.h`
  (`src/lib/openjp2/CMakeLists.txt:117`); `jp2.h` and the rest are
  private.
- `git diff v2.5.4 HEAD -- openjpeg.h`: a single hunk, +18 lines, all
  new public fields appended to `opj_image_t`: `res_x`, `res_y`
  (resolution boxes, `83dd3232`) and `xmp_buf/xmp_len`,
  `exif_buf/exif_len`, `metadata_boxes/metadata_boxes_size` (EXIF/XMP
  'uuid'/'xml ' boxes, `fddf0be6`).
- API: additive only — nothing removed or changed, no new public
  functions (the `jp2.h` additions are private, not installed) →
  source-compatible.
- ABI: **broken** — `opj_image_t` layout/size changed (about +56 bytes
  on 64-bit); binaries built against v2.5.4 headers are not guaranteed
  to work against the 2.6.1 library.
- `NEWS.md` line "No API/ABI break compared to v2.5.4" was wrong →
  replaced with an accurate API/ABI statement.
- SOVERSION: **bumped 7 → 8 (user decision, 2026-12-15)** —
  `CMakeLists.txt` updated (history table comment + default value).
  NEWS/CMake/handoff changes committed in `b61b79dd`.

## Next steps

1. #1657 applied (exact upstream 2-line DWT fix, no test — upstream
   has none; dynamically verified before and after).
2. Security queue from the full PR rescan: **exhausted** —
   #1682 applied (2026-12-18, after local reproduction);
   #1702 applied as a non-security quality fix (2026-12-18, after
   sanitizer verification on a truncated-codestream corpus);
   #1703 applied as a non-security CLI-tool fix with the upstream
   test (2026-12-18, after ASan/UBSan verification, no security
   issues introduced) — all three are 2.6.2 content (committed
   after the `2.6.1` tag);
   #1624/#1616 (CVE-2023-39327) skipped, to re-verify in the future;
   #1131/#1442/#1219/#1171 skipped (see "Fixes evaluated but NOT
   applied").
3. Pre-release check (2026-12-15): full Release build with
   `BUILD_TESTING=ON` + `BUILD_THIRDPARTY=ON` succeeded (note: the
   fork defaults `BUILD_TESTING` to OFF, and `compare_images` requires
   TIFF, so the tests need the bundled thirdparty); ctest
   self-contained suite: **34/34 passed** (tile encoder/decoder,
   random tile access, decode-area, outfor-too-long, unit tests —
   includes the #1558/#1674/#1664/#1665/#1699 regressions).
   Data-dependent tests (`ETS-*`/`NR-*`/`testjp2`, ~1300) were NOT run:
   they need an `openjpeg-data` clone at `../data` (or
   `OPJ_DATA_ROOT`) — optional, not done.
4. Remaining release steps (user): tag `2.6.2` on the release line
   (branch `more_fixes`, no `v` prefix). `2.6.1` is already tagged
   (at `25ed05a1`).
