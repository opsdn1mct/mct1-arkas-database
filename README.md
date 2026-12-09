# ARKAS Master Data — Pure Master (SDN 1 Muara Ciujung Timur, ARKAS 4)

Clean, combined extract of the ARKAS 4 master data, built 9 Dec 2026 from the
school's ARKAS 4 master database export (snapshot 9 Dec 2026).

**Pure master means:** only the three master tables, nothing else. No
Kegiatan → Rekening mapping, no amounts from the school budget, no BKU/BPU
data. See "Why there is no Kegiatan → Rekening mapping" below.

**Choosing codes? Start with `GUIDE.md` + `examples.json`.** The dataset
alone verifies codes; the guide teaches how to choose them, with 13 worked
cases (printer, catur, lemari, kipas, ESPS, CCTV, upah tukang, and the
routine ones).

## Files

- `arkas-master.json` (2.3 MB) — the whole dataset, one JSON object.
- `GUIDE.md` — how to choose Kegiatan and Rekening Belanja for a purchase:
  the three-question method, the threshold test, and worked cases.
- `examples.json` — the same 13 worked cases, machine-readable (for people
  and for AI), each with its reasoning and what is still open.
- `README.md` — this file.

## Source

ARKAS 4 master database export, snapshot 9 Dec 2026:

| Source file | Rows in | Rows out |
|---|---|---|
| `master_kegiatan.csv` | 162 | 162 kegiatan |
| `master_rekening_belanja.csv` | 279 | 279 rekening |
| `master_barang_ssh_all.csv` | 176,250 (cross-join) | 9,202 distinct barang |

Note: an early count said 161 kegiatan / 278 rekening (from a `wc -l` count).
The CSVs actually parse to **162 / 279 data rows** — the last line of each file
has no trailing newline, so `wc -l` undercounts by one. The JSON uses the
parsed counts.

## Structure

Three independent lists. The one real link inside the master data is
barang → rekening (see below).

- **`kegiatan`** — one per master row, sorted by `kode` (trailing dot stripped,
  e.g. `05.08.02`). Fields: `kode`, `program`, `komponen`, `kegiatan`,
  `flag_honor` (boolean; 4 kegiatan carry it).
- **`rekening`** — one per master row, sorted by `kode`. Fields: `kode`,
  `jenis_belanja` (`Operasional` / `Alat dan Mesin` / `Aset`),
  `rekening_belanja` (official name), `is_list_barang` (boolean).
- **`barang`** — one per distinct `kode_barang`, sorted by it. Fields:
  `kode_barang` (full string — this IS the barang key), `uraian`, `satuan`,
  `harga_barang`, `batas_bawah`, `batas_atas` (SSH ceiling per unit/eksemplar),
  `rekening` (linked rekening, see below).

## How to read it

1. Find a **kegiatan** by `kode` (e.g. `05.08.02` Pengadaan Peralatan Sekolah)
   for its program and wording.
2. Find a **rekening** by `kode` for its official name and jenis belanja.
3. Find **barang** by `rekening` to see the items ARKAS links to that account,
   with the SSH ceiling (`batas_atas`) per unit. Or search `barang` by `uraian`
   and read its `rekening` + `batas_atas`.

Example: `ESPS B. INDONESIA SD/MI KLS.3/KM` → `rekening: 5.2.05.01.01`,
`batas_atas: 153000` per eksemplar. `Kipas Angin` → `5.2.02.05.02.0006`.
`CCTV` → `5.2.02.05.01.0005`. `Papan Catur` → `5.1.02.01.01.0034`,
`batas_atas: 370000`.

## Why there is no Kegiatan → Rekening mapping

ARKAS does not ship a Kegiatan → Rekening mapping as master data, and we
verified that directly against the app on 9 Dec 2026. The app's own call for
the Rekening Belanja dropdown (`tata_usaha:getRekeningBelanjaByPeriode`) is
period-scoped: asked for all 162 kegiatan with the November period, it
returned rekening for only 11 kegiatan — exactly the 13 pairs that school had
budgeted in November. The link is determined per period by the school's budget
(RKAS), not by a master table. Any Kegiatan → Rekening list is therefore
usage (what a school budgeted), not master data, and is deliberately not in
this file. The school keeps its own period usage maps separately.

## The cross-join warning (read this before using the raw export)

`master_barang_ssh_all.csv` is a **cross-join**: every barang appears under
every rekening (176,250 rows = 9,202 barang × ~19 rekening values shown).
Its `kode_rekening` column is therefore meaningless — ESPS appears under
"Belanja Modal Compressor". In this dataset every barang was deduplicated by
`kode_barang` (0 conflicts: the same `kode_barang` always carries the same
uraian/satuan/prices), and its linked rekening was taken from the `kode_barang`
suffix after `-1-` / `-4-` (e.g. `…-1-520205020006` → `5.2.02.05.02.0006`).
Never read a barang's rekening off a raw row of that file.

## What was dropped and why

- Internal `id` columns (kegiatan, rekening) and `id_barang` — `kode` /
  `kode_barang` is the key, the ids are ARKAS-internal and carry no meaning.
- The row-level `kode_rekening` / `jenis_belanja` / `rekening_belanja` of the
  barang cross-join — meaningless per the warning above; the linked rekening
  is stored once per barang instead.
- All Kegiatan → Rekening link aggregates and any school budget amounts —
  not master data (see above). No rupiah from the school's budget appears
  anywhere in this file.

## Known limits / anomalies

- **Printer hardware: the master DOES link it — just not to the old code.**
  The old code `5.2.02.02.0003` (used for a Printer Epson L5190, kegiatan
  `05.09.04`) does not exist in `master_rekening_belanja` at all — the whole
  `5.2.02.02.*` family is absent. But the barang master links 13
  printer-hardware entries (Epson L5290, L3550, L6580, L6290, generic
  "Printer") to **`5.2.02.10.02.0003`** (Belanja Modal Peralatan Personal
  Computer), e.g. L5290 ceiling Rp5.919.000, L3550 Rp4.800.000, L6580
  Rp20.000.000. (Correction 9 Dec 2026: an earlier version of this file
  wrongly said no printer-hardware barang exists. The 25 ink/ribbon entries
  sit under `5.1.02.01.01.0029`; printer maintenance sits under
  `5.1.02.03.02.0117` / `0405`, ceiling Rp690.000.) No master row was invented
  for any of this.
- **3 barang link to a rekening missing from the master:**
  `5.1.02.02.01.0090` (ANBK/TKA honor items: Honor Pengawas Ujian, Operator
  TIM Proktor, Operator TIM Teknis; ceilings 150.000 / 200.000 / 200.000).
- **1 barang has no linked rekening (`null`):** `02.10.04.01.02.` ("Teralis") —
  no suffix and no mappable prefix.
- **1 barang had a 13-digit suffix** (`Internet 10-20Mbps`,
  `…-4-5102020100631`); the first 12 digits were used →
  `5.1.02.02.01.0063`, matching its prefix.
- **Parent codes:** 1,434 barang link to `5.2.05.01.01` and 30 to
  `5.2.05.01.02` — 8-digit parent codes with no subject sub-code. For books
  the subject (`0004`/`0005`/`0006` …) is chosen at entry from
  `master_rekening` (e.g. B. Indonesia → `0005`, Matematika → `0006`).
- **Suffix vs asset-prefix divergence (1,506 barang, 9 patterns):** for these,
  the barang's asset/beban classification prefix differs from its
  suffix-linked rekening — e.g. all 1,434 books carry asset class
  `5.2.05.01.01.0001` (Buku Umum) in the prefix but the parent
  `5.2.05.01.01` in the suffix; serial books link to langganan `0062`;
  ANBK honor items link to `0090`. The dataset follows the suffix rule as
  specified; the prefix is the asset classification, not the purchasing
  rekening.
- **No "Lemari Plastik" barang entry exists** in the master (neighbours:
  "Lemari Kayu" → `5.2.05.01.01.0004`, "Almari-Kayu" →
  `5.2.02.05.02.0001`).
- **`harga_barang` is 0 for most barang rows** — kept as-is, never invented.
  Use `batas_atas` as the SSH ceiling, not `harga_barang`.
- **Snapshot, not live data.** Re-export from ARKAS and rebuild if the master
  changes; the counts in `meta` are the check for that.

## Published

Public repo [`opsdn1mct/mct1-arkas-database`](https://github.com/opsdn1mct/mct1-arkas-database),
commit `a5fc2286` (9 Dec 2026): `arkas-master.json` + `README.md`. The guide
(`GUIDE.md` + `examples.json`) followed as a second commit.
