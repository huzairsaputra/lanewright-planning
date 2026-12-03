<!--
Layout of docs/sprints/uat-{nn}.md, one per sprint. Document language = the backlog's language.
For Indonesian use exactly the terms in the table below; any other language translates every
heading, label and fixed line. Item IDs, paths, field and header names stay as they are. Roles,
not names, except the approver the user names. Delete these comments.

| English | Indonesian |
|---|---|
| Sprint {nn} UAT (blackbox) | UAT Sprint {nn} (blackbox) |
| Item / Value | Ruas / Isi |
| Source / Created / Status | Sumber / Dibuat / Status |
| pending product-owner decisions / pending execution / executed | menunggu keputusan PO / menunggu eksekusi / sudah dieksekusi |
| Part 1: Decisions for the product owner | Bagian 1: Keputusan untuk PO |
| D-id / Items / Family / Situation / Options / Suggested default / Risk / Decision | D-id / Item / Kelompok / Situasi / Pilihan / Usulan baku / Risiko / Keputusan |
| High / Medium / Low | Tinggi / Sedang / Rendah |
| Not asked | Tidak ditanyakan |
| Part 2: Scenarios | Bagian 2: Skenario |
| Ready / Pending | Siap / Tertunda |
| ID / Item / Technique / Scenario / Request / Expected result / Source / Result | ID / Item / Teknik / Skenario / Permintaan / Hasil yang diharapkan / Sumber / Hasil |
| pending decision D-nn | menunggu keputusan D-nn |
| Part 3: Acceptance minutes (draft) | Bagian 3: Berita acara (draf) |
| Item / Scenarios / Result / Open decisions | Item / Skenario / Hasil / Keputusan terbuka |
| pass / fail / blocked | lulus / gagal / terhambat |
| Sign-off | Persetujuan |
| Approved by / Role / Date / Open decisions accepted | Disetujui oleh / Peran / Tanggal / Keputusan terbuka yang diterima |
-->

# Sprint {nn} UAT (blackbox)

| Item | Value |
|---|---|
| Source | `docs/sprints/sprint-{nn}-backlog.md` (text only, no code read) |
| Created | <YYYY-MM-DD> |
| Status | pending product-owner decisions / pending execution |

## Part 1: Decisions for the product owner

<!-- One row per behaviour, High first, then Medium, at most 25 rows. Decision stays empty until
the user answers. The suggested default is a suggestion, not an expected result. -->

| D-id | Items | Family | Situation | Options | Suggested default | Risk | Decision |
|---|---|---|---|---|---|---|---|
| D-01 | BE-2, BE-3 | identity | Request without the user header, or with an empty value | 401 or 400 | 401, nothing stored | High | |

Not asked: <one line each: the situation and why it was not asked (covered by a sibling item,
presentation only, or cut by the cap)>.

## Part 2: Scenarios

### Ready

| ID | Item | Technique | Scenario | Request | Expected result | Source | Result |
|---|---|---|---|---|---|---|---|
| S-01 | BE-1 | BV | Rating on the upper limit | `POST /things` `X-User-ID: u1` `{"rating":5}` | 201 with the stored record | text: BE-1 | |

### Pending

| ID | Item | Technique | Scenario | Request | Expected result | Source | Result |
|---|---|---|---|---|---|---|---|
| S-20 | BE-2 | DT | Request without the user header | `GET /things` (no header) | pending decision D-01 | decision: D-01 | |

## Part 3: Acceptance minutes (draft)

| Item | Scenarios | Result | Open decisions |
|---|---|---|---|
| BE-1 | S-01, S-02 | | none |

Status: pending product-owner decisions / pending execution.

<!-- Leave the four fields empty until the user explicitly gives them. Never fill a name, role or
date yourself, and never a Result: nothing was executed. -->

Approved by: ____   Role: ____   Date: ____   Open decisions accepted: ____
