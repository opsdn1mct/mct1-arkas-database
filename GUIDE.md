# How to choose Kegiatan and Rekening Belanja for a purchase

A practical guide for using `arkas-master.json` to pick the right codes in
ARKAS 4. Read it with `examples.json` — every case below is in there,
machine-readable, with its reasoning.

## The short answer

The master data can **verify** your codes and **narrow** your choices, but it
cannot **decide** them for you. Choosing codes takes three questions, and only
the first one is answered by the dataset alone:

1. **What exactly are you buying?** — answered by `barang`: search by `uraian`
   and read its linked `rekening` and SSH ceiling (`batas_atas`).
2. **New purchase, repair, or service — and what does one unit cost?** —
   answered by the rules, not the data: a new durable item at or above
   Rp1.000.000 per unit is modal (`5.2`), below it is barang (`5.1.02.01`),
   a repair is pemeliharaan (`5.1.02.03`), work done by someone is jasa
   (`5.1.02.02`). Same item, different code, depending on price and nature.
   (Threshold: Perbup Lebak 72/2018 — confirm the current regulation before
   relying on it.)
3. **What activity is it for?** — answered by purpose: read the `kegiatan`
   wording (`program` + `kegiatan`) and pick the activity the purchase serves.
   No table in ARKAS links purchases to activities; the person entering the
   data makes this call.

Then verify: the price against the SSH ceiling, the rekening exists in
`rekening`, and the kegiatan wording matches the purpose. If any check fails,
stop — do not invent a code.

Two practical facts about ARKAS itself:

- The Rekening Belanja dropdown only offers rekening that were **budgeted for
  that kegiatan in that period**. If your rekening is not offered, it usually
  means it was never budgeted there — budget it in the RKAS first, don't force
  a different rekening.
- The dropdown **narrows, it does not decide**. It will offer wrong codes too
  (see the Papan Catur case below). The human still picks by the nature of the
  goods.

## The method, step by step

**Step 1 — Find the barang.** Search `barang` by `uraian`. Note its `rekening`
and `batas_atas` (SSH ceiling per unit). If the exact item is not in `barang`,
find the closest kind and read its rekening — or go to Step 2 with the
`rekening` list and pick by official name.

**Step 2 — Apply the nature + threshold test.** Ask: is it a new purchase, a
repair, or a service? Then the price per unit against Rp1.000.000:

| Nature | Price per unit | Code family |
|---|---|---|
| New durable goods | ≥ Rp1.000.000 | Modal `5.2` |
| New goods | < Rp1.000.000 | Barang `5.1.02.01` |
| Repair / maintenance | any | Pemeliharaan `5.1.02.03` |
| Work by a person | any | Jasa `5.1.02.02` |
| Books | any | Modal buku `5.2.05.01.01` (subject sub-code at entry) |

**Step 3 — Pick the kegiatan by purpose.** Read the `kegiatan` wordings under
the matching `program`. The purchase serves that activity — that is the
kegiatan. A printer bought for the office and printer ink bought for learning
support can sit under different kegiatan (see the printer case).

**Step 4 — Verify.** Price ≤ `batas_atas`? Rekening exists in `rekening`?
Kegiatan wording matches the purpose? If the rekening does not exist in the
master (see the printer hardware case), do **not** type it in from memory —
check the ARKAS picker and, if it is absent there too, confirm with Dinas.

## Worked cases

### Printer — one machine, two codes

- **Tinta printer (ink):** `barang` lists printer ink under
  `5.1.02.01.01.0029` (Bahan Komputer). The kegiatan wording for `06.05.08`
  literally names it: "Pembelian Bahan Habis Pakai … (termasuk ATK, Tinta
  Printer, …)". So: **kegiatan `06.05.08` + rekening `5.1.02.01.01.0029`**.
- **Printer hardware (e.g. Epson L5190, Rp5.200.000):** the kegiatan exists —
  `05.09.04` "Pengadaan Printer, Printer+Scanner, dan Scanner" — and so does
  the right rekening. The master links 13 printer-hardware barang (Epson
  L5290, L3550, L6580, L6290, generic "Printer") to **`5.2.02.10.02.0003`**
  (Belanja Modal Peralatan Personal Computer): a printer is a
  personal-computer peripheral, so it is modal there. So: **kegiatan
  `05.09.04` + rekening `5.2.02.10.02.0003`**. Two caveats: the L5190 model
  itself is not listed by name (closest are L5290, ceiling Rp5.919.000;
  L3550, Rp4.800.000; L6580, Rp20.000.000), and the old code `5.2.02.02.0003`
  **does not exist in the master at all** (the whole `5.2.02.02.*` family is
  absent). (Correction 9 Dec 2026: this guide first said no printer-hardware
  barang exists — wrong; the search tool caught it. If you used the old code,
  correct it to `5.2.02.10.02.0003`.)

### Papan Catur — the dropdown offers the wrong code

A chess set for an extracurricular competition is a **new purchase**, not a
repair. Correct: **kegiatan `03.03.07`** (Pelaksanaan Kegiatan
Ekstrakurikuler) **+ rekening `5.1.02.01.01.0034`** (Perlengkapan Pendukung
Olahraga), ceiling Rp370.000. ARKAS will also offer `5.1.02.03.02.0505`
(pemeliharaan peralatan permainan) under `05.08.05` (Pemeliharaan
Perlengkapan Sekolah) — that is the repair code for a game set you already
own, not the purchase code. The dropdown narrows; you decide by nature.

### Lemari — same item, different code by price

- **Lemari Plastik Sedang, Rp1.200.000 (1 unit):** above the threshold, so
  modal. **Kegiatan `05.08.02` + rekening `5.2.02.05.02.0001`** (Belanja Modal
  Mebel). Open point: the sub-code `0001` vs `0004` is undecided — no
  "Lemari Plastik" entry exists in the barang master to settle it; confirm in
  the ARKAS picker or with Dinas.
- **Same kind, Rp500.000 (1 unit):** below the threshold, so it stays barang:
  **`5.1.02.01.01.0030`** (Perabot Kantor), ekstrakomptabel, not modal.

### Kipas Angin — the master link is the "if modal" link, not the purchase code

`barang` links Kipas Angin to modal `5.2.02.05.02.0006`. That is the code **if**
the item were modal. At Rp350.000 per unit it is below the threshold, so the
purchase code is barang **`5.1.02.01.01.0030`**. The suffix link tells you the
item's family, not the code for your price.

### Buku ESPS — subject code chosen at entry

Books are modal at any price: parent rekening `5.2.05.01.01`, and the subject
sub-code is chosen when entering: B. Indonesia → `0005`, Matematika → `0006`.
Ceilings are per eksemplar (e.g. B. Indonesia KLS.3 Rp153.000, KLS.5
Rp150.000; Matematika KLS.5 Rp147.000). The kegiatan for ESPS (buku teks
`05.02.03` vs pengayaan/referensi `05.02.05`) is still open — confirm by the
book's function.

### CCTV — threshold again

CCTV Rp450.000: below the threshold, so barang **`5.1.02.01.02.0003`**. The
master links CCTV to modal `5.2.02.05.01.0005` — that applies only if the unit
price reaches the threshold.

### Upah tukang — jasa, never barang

Wages for repair work are **`5.1.02.02.01.0016`** (Belanja Jasa Tenaga
Penanganan Prasarana dan Sarana Umum / Upah Tukang). Never code wages as
barang (`0003`) — that was the old mistake, caught in reconciliation.

### The routine ones

- **Snack KKG:** kegiatan `04.06.02` + `5.1.02.01.01.0055`.
- **Internet:** kegiatan `06.07.05` + `5.1.02.02.01.0063`.
- **Listrik token:** kegiatan `06.07.01` + `5.1.02.02.01.0061`.

## What this dataset cannot do for you

- It cannot pick the kegiatan for a purchase — that needs the activity's
  purpose, which only the person entering the data knows.
- It cannot apply the threshold or the new-vs-repair test — those need the
  price and the nature of the goods.
- It cannot supply a code that is not in the master (printer hardware). When
  that happens it tells you the code is missing, which is the useful answer.
- It cannot tell you what was budgeted in a period — the dropdown only shows
  budgeted rekening, so a missing offer usually means a budgeting question,
  not a coding question.

## For AI users

Use `arkas-master.json` as the lookup base (verify every code exists before
using it) and `examples.json` as the reasoning base (how the three questions
are applied). Never invent a code, never fill a gap from a similar-looking
code, and never treat an observed usage as a rule. If a code is not in the
master, say so and name what to check next — the printer case is the model.
