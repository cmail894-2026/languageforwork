# Stroke-order data (My Japanese)

[English](#english) | [日本語](#日本語)

## English

Stroke-order data used in the kana course, the stroke-order games, the kanji list and the word notebook of the app **My Japanese** (Language for Work).
This folder contains only stroke and glyph-shape data. It contains no lesson content, no app source code and no personal data.

### Files

| File | What it is | Characters | Licence |
|---|---|---|---|
| `kana-strokes.json` | Stroke paths and stroke-number positions of the hiragana and katakana, in stroke order | 163 | CC BY-SA 3.0 (adapted from KanjiVG) |
| `kanji-strokes.json` | Stroke paths and stroke-number positions of 13 kanji used in the stroke-order quiz (万 上 中 九 右 女 左 必 書 母 生 田 車) | 13 | CC BY-SA 3.0 (adapted from KanjiVG) |
| `vocab-kanji-strokes.json` | Stroke paths and stroke-number positions of the kanji used in the word book and the kanji list | 749 | CC BY-SA 3.0 (adapted from KanjiVG) |
| `kana-brush.json` | Brush-shaped strokes for the kana stroke-order animation: variable-width disks along the KanjiVG centre lines, stroke-end shapes (tome / hane / harai), timing tables, label and number positions | 163 | CC BY-SA 3.0 (adapted from KanjiVG) |
| `kana-glyphs.json` | Kana glyph outlines aligned to the KanjiVG strokes. `d` = outlines from the Klee One SemiBold font. `m`, `v`, `w`, `r`, `n` = KanjiVG strokes adapted to the glyph (masks, lines, widths, per-stroke regions, number positions) | 163 | `d`: SIL Open Font License 1.1 (see `OFL.txt`). `m`, `v`, `w`, `r`, `n`: CC BY-SA 3.0 (adapted from KanjiVG) |
| `note-strokes.json` | Per-stroke regions, lines and widths for the word-notebook tracing animation (kanji and kana). The KanjiVG centre lines were moved onto the Klee One glyphs and each glyph was divided among its strokes. Values are stored in a compact text encoding (decoded by the app) | 910 (748 kanji, 162 kana) | CC BY-SA 3.0 (adapted from KanjiVG). The region boundaries follow the Klee One glyph outlines (SIL Open Font License 1.1, see `OFL.txt`) |
| `make_kana_strokes.py` | Script used to make `kana-strokes.json` (October 2026 version) | — | — |
| `OFL.txt` | Copyright notice of Klee One and the full text of the SIL Open Font License 1.1 | — | — |

Each JSON file also records its sources, licences and changes in its `source` (or `license` / `attribution` / `changes`) fields.
The Klee One glyph outlines of the word-book kanji themselves are not in this folder (they contain no KanjiVG data).

### KanjiVG

- KanjiVG is copyright Ulrich Apel and released under the Creative Commons Attribution-Share Alike 3.0 licence.
- https://kanjivg.tagaini.net/ / https://github.com/KanjiVG/kanjivg
- Source commit: `70a0b7ae0c18ceb5cb358274b029cce0234a43bc` (files `kanji/<hex>.svg`), for every file in this folder
- Licence: **Creative Commons Attribution-Share Alike 3.0 Unported** — https://creativecommons.org/licenses/by-sa/3.0/
- Changes made by Language for Work:
  - `kana-strokes.json`, `kanji-strokes.json`, `vocab-kanji-strokes.json`: only the stroke paths (`d` attributes, in stroke order) and the stroke-number positions were extracted from the SVG files and stored as JSON. The paths are unchanged.
  - `kana-brush.json`: brush-shaped strokes were built from the stroke centre lines (variable-width disks, entry stamps); short hooks were lengthened, turned-back stroke ends were trimmed (closed loops kept); overlapping or hidden stroke numbers were moved; timing tables and label boxes were added.
  - `kana-glyphs.json`: stroke ends were extended; the strokes and numbers of the dakuten / handakuten marks were moved to match the Klee One glyphs; each glyph was divided among its strokes (regions `r`) and the lines `v` were extended to the farthest glyph pixels of each stroke; some numbers were moved so that the number badges do not overlap.
  - `note-strokes.json`: the stroke centre lines were moved onto the Klee One glyphs, extended at the ends and simplified; each glyph was divided among its strokes.
  - In the public copy of `kana-brush.json`, internal review notes and file paths were removed from the `endsSource` metadata. All other data is identical to the copy bundled in the app.

You may share and adapt the KanjiVG-derived data under the terms of CC BY-SA 3.0: give appropriate credit to KanjiVG / Ulrich Apel, indicate changes, and distribute your adaptations under the same licence.

### Klee One

- Klee One SemiBold — Copyright 2020 The Klee Project Authors (https://github.com/fontworks-fonts/Klee), Fontworks Inc.
- Source: https://github.com/google/fonts/tree/main/ofl/kleeone (commit `130fcfb0ff422fec96b335616b2ca99f91914792`)
- Licence: **SIL Open Font License 1.1** — full text in `OFL.txt` (also https://openfontlicense.org)
- The `d` outlines in `kana-glyphs.json` were taken from the font (subset, converted to SVG paths in a 109 x 109 box) and remain under the SIL Open Font License 1.1.

### Versions

| App data | Date | Matches |
|---|---|---|
| This folder | 2026-12-23 | My Japanese app 1.2.5 (content packs `ja-2026.12.23-3`), stroke data last changed in `ff4f208c` (2026-12-22): `vocab-kanji-strokes.json` and `note-strokes.json` gained 24 kanji |
| Previous update | 2026-11-29 | App source `8b1f039c` (content packs `ja-2026.11.28-4`): 725 kanji in `vocab-kanji-strokes.json` |
| Previous update | 2026-10-24 | `kanji-strokes.json`, older `kana-brush.json` and `kana-glyphs.json` |
| First version | 2026-10-23 | `kana-strokes.json` |

SHA-256 of the files in this version:

```
837718741236c2c427b87caa5cc398a5dc77a68ed8d1ecdf6c36dd1c6b47c83c  kana-strokes.json
59543f7ca3428902124445256c4a3e7d684d52aa71e672416182fd854274316d  kanji-strokes.json
18a9d75d54f500273acd9254084b55ecfe5cecf3589f01d6705afe38706515e7  vocab-kanji-strokes.json
83640b2cfd315dd25138516e9b304c4dede42d8e1f93c5e3feabf5537591a989  kana-brush.json
51c03259be22e110c2ef329e150bcb86973c934d005bdeeb857211dab818aa5f  kana-glyphs.json
545bfa9c456d1d83538197de6e4d417e21f912a7825fe9237634bed9e462953f  note-strokes.json
```

## 日本語

アプリ **My Japanese**(Language for Work)の、かなの講座・書き順のゲーム・かんじの一覧・ことばノートで使う書き順のデータです。
このフォルダにあるのは字の線と字の形のデータだけです。教材・アプリのコード・個人の情報は入っていません。

### ファイル

| ファイル | 中身 | 字の数 | ライセンス |
|---|---|---|---|
| `kana-strokes.json` | ひらがな・カタカナの画の線と番号の位置(書き順の順) | 163 | CC BY-SA 3.0(KanjiVG の改変物) |
| `kanji-strokes.json` | 書き順のクイズの漢字13字の画の線と番号の位置 | 13 | CC BY-SA 3.0(KanjiVG の改変物) |
| `vocab-kanji-strokes.json` | 単語帳・かんじの一覧の漢字の画の線と番号の位置 | 749 | CC BY-SA 3.0(KanjiVG の改変物) |
| `kana-brush.json` | かなの書き順の動きの筆の形(KanjiVG の中心線に沿った太さの変わる円・とめ/はね/はらい・時間の表・ラベルと番号の位置) | 163 | CC BY-SA 3.0(KanjiVG の改変物) |
| `kana-glyphs.json` | KanjiVG の画に合わせたかなの字形。`d` = Klee One SemiBold の輪郭。`m`・`v`・`w`・`r`・`n` = 字に合わせた KanjiVG の画(型・線・幅・画ごとの範囲・番号の位置) | 163 | `d`:SIL Open Font License 1.1(`OFL.txt`)。`m`・`v`・`w`・`r`・`n`:CC BY-SA 3.0(KanjiVG の改変物) |
| `note-strokes.json` | ことばノートのなぞりの動きの、画ごとの範囲・線・幅(漢字とかな)。KanjiVG の中心線を Klee One の字に動かし、字を画ごとに分けたもの。値は短い文字の符号で保存(アプリが読み戻す) | 910(漢字748・かな162) | CC BY-SA 3.0(KanjiVG の改変物)。範囲の縁は Klee One の輪郭に沿う(SIL OFL 1.1・`OFL.txt`) |
| `make_kana_strokes.py` | `kana-strokes.json` を作った道具(2026年10月の版) | — | — |
| `OFL.txt` | Klee One の著作権の表示と SIL Open Font License 1.1 の全文 | — | — |

各 JSON の `source`(または `license`・`attribution`・`changes`)にも出典・ライセンス・変えた所を書いています。
単語帳の漢字の Klee One の輪郭そのもの(KanjiVG を含まない)は、このフォルダには置いていません。

### KanjiVG

- KanjiVG の著作権は Ulrich Apel にあり、クリエイティブ・コモンズ 表示-継承 3.0 で公開されています。
- 出典:https://kanjivg.tagaini.net/ ・ https://github.com/KanjiVG/kanjivg
- 元のコミット:`70a0b7ae0c18ceb5cb358274b029cce0234a43bc`(このフォルダのすべてのファイル)
- ライセンス:**CC BY-SA 3.0 非移植** — https://creativecommons.org/licenses/by-sa/3.0/deed.ja
- 変えた所:上の English の「Changes」と同じ(線だけを取り出した/筆の形を作った/字の形に合わせて動かし、画ごとに分けた)。公開の `kana-brush.json` は、`endsSource` の中の内部の確認の記録とファイルの場所だけを除きました(ほかはアプリの物と同じ)。

KanjiVG から作ったデータは、CC BY-SA 3.0 の条件(KanjiVG・Ulrich Apel の表示、変えたことの明示、同じライセンスでの公開)のもとで、共有・改変できます。

### Klee One

- Klee One SemiBold — Copyright 2020 The Klee Project Authors(https://github.com/fontworks-fonts/Klee)・Fontworks Inc.
- ライセンス:**SIL Open Font License 1.1**(全文は `OFL.txt`)。`kana-glyphs.json` の `d` はフォントの輪郭(字を絞り、109×109 の枠の SVG の線に変えた物)で、OFL 1.1 のままです。

### 版

アプリ 1.2.5(教材の束 `ja-2026.12.23-3`)と同じデータです(書き順のデータの最後の変更は `ff4f208c`・2026-12-22。`vocab-kanji-strokes.json` と `note-strokes.json` に漢字24字を足しました)。各ファイルの SHA-256 は上の English の表のとおり。
