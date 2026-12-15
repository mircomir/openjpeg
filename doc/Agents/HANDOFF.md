# Handoff — fork OpenJPEG, rami `2_6_1`

> Questo file è il punto di riferimento dello stato del lavoro sul fork
> `mircomir/openjpeg`. Aggiornarlo a ogni modifica applicata (fix, versione,
> changelog, decisioni dell'utente).

**Ultimo aggiornamento:** 2026-12-15

## Obiettivo

Preparare il rilascio **OpenJPEG 2.6.1** (NON ancora rilasciato) sul branch
`2_6_1`, partendo da v2.5.4 + commit già presenti nel fork, aggiungendo i fix
di sicurezza upstream aperti (uno per uno, su decisione dell'utente) e
documentando tutto in `NEWS.md` / `CHANGELOG.md`.

## Riferimenti repository

- Fork (remote `origin`): `https://github.com/mircomir/openjpeg`
- Upstream (remote `upstream`): `https://github.com/uclouvain/openjpeg`
- **Punto di sync fork ↔ upstream:** commit `8314119b` (merge PR upstream #1666,
  5 set 2026) = HEAD di upstream master al 2026-12-15. **Niente è stato
  mergeato upstream oltre il base del fork**: tutti i fix nuovi sono PR aperti
  (72 open al 2026-12-15).
- Versione: `2.6.1` (`CMakeLists.txt` linee 27–29); SOVERSION resta `7`.
  La cartella di include installata diventa `include/openjpeg-2.6`
  (`OPENJPEG_INSTALL_SUBDIR`, CMakeLists.txt:112).

## Versione bump — fatto e COMMITTATO

Commit `4a6575c8` "Prepare for OpenJPEG v2.6.1 release":
- `CMakeLists.txt`: versione 2.6.1 + riga `# 2.6.1 | 7` nella tabella SOVERSION
- `appveyor.yml`: `version: 2.6.1.{build}`
- `NEWS.md`: sezione `## OpenJPEG 2.6.1 (Dec 2026)`
- `CHANGELOG.md`: entry `## [v2.6.1] (2026-12-15)` (link al fork, stile
  "Merged pull requests")

## Fix di sicurezza inclusi nella 2.6.1 — COMMITTATI (già nel fork pre-2.6.1)

| Commit | Fonte | Fix |
|---|---|---|
| `bdc11ff1` | fork PR #3 (backport di PR upstream) | 7 fix: tcd OOB read `opj_tcd_get_decoded_tile_size` (#1640); t2/tcd precinct OOB + NULL tag-tree (#1661); tcd overflow `cw*ch` in `opj_tcd_init_tile` (#1662, rivisto in 64 bit); dwt heap overflow risoluzione a zero righe (#1674, con test); tcd slack code-block terminati (#1649); color heap overflow ICC YCbCr 8-bit (#1651); stack overflow `-OutFor` compress/decompress (#1664/#1665, con test) |
| `91d08b11` | upstream PR #1621 | heap buffer overflow in `opj_j2k_read_sod` |
| `839936aa` | upstream PR #1628 | integer overflow in `opj_pi_initialise_encode()` (allocazione insufficiente) |
| `91966314` | upstream PR #1666 | MCO: `m_dc_level_shift` non resettato con zero stage |

Altri commit post-2.5.4 nel fork (non di sicurezza): EXIF/XMP Photoshop
(`fddf0be6`, = upstream PR #1676 ancora aperto), image resolution boxes
(`83dd3232`, = upstream PR #1675 ancora aperto), NEON IDWT, Windows ARM64,
tile-part interleaved (#1644), warning fixes, CMake ≥ 3.10, pkgconfig fix.

## Fix APPLICATI in questa sessione — COMMITTATI

### upstream PR #1699 — division by zero in `opj_tcd_get_decoded_tile_size()`
Commit `16215fc3`. **Decisione utente:** confermato corretto, mantenere.
Changelog aggiornato.
Cambiamenti:
- `src/lib/openjp2/tcd.c:1456`: `if (h > 0 && UINT_MAX / w < h)` →
  `if (w > 0 && h > 0 && UINT_MAX / w < h)` (w=0 con componente subsampled
  + offset dispari → divisione per zero/UB)
- `tests/unit/CMakeLists.txt`: aggiunto `test_tcd_zero_width_tile`
- `tests/unit/test_tcd_zero_width_tile.c`: NUOVO, 3 casi (w=0, 2-comp 4:2:2
  offset dispari, h=0) — stream J2K hardcoded in memoria, no file
- `NEWS.md` + `CHANGELOG.md`: voci nella sezione 2.6.1

## Fix IN REVISIONE — attesa decisione utente

### upstream PR #1693 — heap-buffer-overflow in `opj_j2k_get_tile_data()`
**Stato:** presentato con analisi completa, **niente applicato**. Utente non ha
ancora deciso.
- Bug: `opj_get_tile_dimensions()` (`src/lib/openjp2/j2k.c:12889`) usa
  `ceildiv(x1 - x0, dx)` per `l_image_width`, ma la larghezza reale del buffer
  (che lo stesso file calcola a `j2k.c:12502-12509` per `comp->w`) è
  `ceildiv(x1, dx) - ceildiv(x0, dx)`. Con `x0 % dx != 0` lo stride è 1 più
  largo → read OOB nel loop di copia (ASan: fino a 280 byte oltre il buffer).
  Raggiungibile ri-encodando un'immagine decodificata con `XOsiz` dispari +
  componente subsampled + ≥2 tile. Read (non write).
- Fix: 2 righe a `j2k.c:12889`:
  ```c
  *l_image_width = opj_uint_ceildiv(l_image->x1, l_img_comp->dx) -
                   opj_uint_ceildiv(l_image->x0, l_img_comp->dx);
  ```
- Verificato: contesto fork identico al diff; formula nuova coerente con
  l'allocazione reale; nessun cambio se `x0 % dx == 0`.
- Upstream **non include test**. Da decidere: applicare così + eventuale test
  di regressione (encode `XOsiz=1` + subsampling + 2 tile).

### upstream PR #1702 — `opj_t2_read_packet_data`: mantenere layer precedenti di code-blocks troncati
**Stato:** presentato con analisi completa, **niente applicato**. Utente non ha
ancora deciso.
- **Non è un fix di memory safety**: è un miglioramento del partial decode.
  In non-strict, un cblk il cui segmento corrente è troncato (o i cblk
  successivi nel pacchetto) venivano marcati `corrupted + numchunks=0` →
  decodificati a zero (blocchi bianchi). Con il fix conservano i dati dei
  layer completi precedenti → decodificano alla qualità dell'ultimo layer
  completo.
- Diff: 2 hunk in `src/lib/openjp2/t2.c` (linee fork ~1440 e ~1479; lo
  sfasamento rispetto al diff upstream è per il backport #1661 già nel
  fork, stessa area file ma funzione diversa).
- Verificato: contesto identico; l'assert `t1.c:2047`
  (`corrupted ⇒ numchunks == 0`) resta soddisfatto; nessun nuovo read/write.
- **Cambia l'output su codestream troncati**; upstream non include test.
  Se si applica, servirebbe un `ctest` completo per capire se reference
  vanno rigenerate.

## Fix upstream NON ancora revisionati (da esaminare uno per uno)

Security (libreria core):
- **#1702** (13 dic) — `opj_t2_read_packet_data`: mantenere layer precedenti di
  code-blocks troncati (diff scaricato)
- **#1695** (10 dic) — integer overflow in `opj_get_encoding_packet_count`
  → allocazione insufficiente (encoder) (diff scaricato)
- **#1690** (2 dic) — `minimum_num_resolutions` → 0 se numresolutions == reduce
  (diff scaricato)

Security (solo tool JPIP, valutare se interessa al fork):
- **#1697** (11 dic) — `parse_JPIPstream()`: OOB read su stream troncati
- **#1694** (8 dic) — stack buffer overflow `get_fieldparam`/`parse_metareq`
- **#1692** (3 dic) — validazione conteggi componenti JPIP SIZ
- **#1687** (24 nov) — `openjpip`: bound `receive_line()` al buffer chiamante
- **#1681** (4 nov) — JPIP: integer overflow in `gene_faixbox()`
- **#1680** (4 nov) — JPIP: reject URL remoti in `target` (SSRF)
- **#1679** (19 ott) — OOM in `opj_j2k_update_image_data()`
- **#1663** (20 ago) — `openjpip`: bound parsing VBAS troncati
- **#1656** (9 lug) — `openjpip`: bound copie campi query parser

Non-security (valutazione opzionale):
- #1703 (14 dic) pgxtoimage: griglia di riferimento con offset/subsampling
- #1698 (11 dic) SSE2 path `dc_level_shift_decode` irreversibile (perf)
- #1696 (10 dic) decode HTJ2K con placeholder passes
- #1682 (9 nov, WIP) sizing nomi file PGX
- #1677 (17 ott) macOS: lookup libreria CLI dopo relocation
- #1672 (4 ott) `opj_decompress`: `-keep-colorspace` + planar RAW/YUV
- #1691 (2 dic) INSTALL.md openSUSE (doc)

## Sovrapposizioni da verificare (PR upstream duplici dei backport già fatti)

- **#1690** vs backport di #1640 (stesso bug `minimum_num_resolutions`):
  #1690 è un approccio alternativo più recente; il backport clamp con `<=`.
  Confrontare prima di applicare #1690 (forse già coperto).
- **#1667** (6 set, AetherAi4) vs backport di #1651 (stesso fix ICC YCbCr
  8-bit): PR diverso/aggiornato; il commit `bdc11ff1` cita #1651. Considerare
  l'allineamento alla versione che upstream preferirà.
- **#1653** (7 lug) vs backport di #1664/#1665 (stesso fix `-OutFor`).
- **#1657** (12 lug, nico) — fix data-loss/assert su tile con resolution
  levels vuoti: stessa area del backport di #1674.

## Processo di lavoro (concordato con l'utente)

1. Esaminare i fix di sicurezza **uno per uno** (diff + analisi + verifica
   applicabilità al fork).
2. L'utente decide se applicare ogni singolo fix; **non applicare nulla senza
   decisione esplicita**.
3. A ogni fix applicato: aggiornare le voci 2.6.1 di `NEWS.md` e
   `CHANGELOG.md` (stili: "Security fixes" / "Merged pull requests", link al
   PR upstream con autore).
4. Tenere aggiornato questo handoff.
5. Committare sul branch `2_6_1` (l'utente decide quando).

## Stato git (al 2026-12-15)

- Branch: `2_6_1`, ultimo commit prima di questo file: `16215fc3`
  ("tcd: guard against division by zero in opj_tcd_get_decoded_tile_size()",
  = fix #1699 + test + voci NEWS/CHANGELOG)
- **Non committati:**
  - `README.md`: sezione "Unmaintained repository" sostituita con
    "About this fork" (fork non ufficiale/sperimentale, non security-oriented,
    nessuna suite CI) — su richiesta esplicita dell'utente
  - `doc/Agents/` (questa cartella, nuova; viene committata insieme al README)

## Prossimi passi

1. Decisione utente su #1693 (eventuale test di regressione).
2. Decisione su #1702 (presentato; non memory-safety, cambia l'output su
   input troncati → verificare con `ctest` se reference da rigenerare).
3. Revisione sequenziale di #1695, #1690 (+ verifica duplicati
   #1667/#1653/#1657).
4. Eventuale gruppo fix JPIP (se si builda il tool JPIP nel fork).
5. Build + `ctest` prima di committare/taggare.
6. Commit dei fix + tag `v2.6.1` al rilascio.
