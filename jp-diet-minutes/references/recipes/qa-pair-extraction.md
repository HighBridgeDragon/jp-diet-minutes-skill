---
name: qa-pair-extraction
description: meeting 全文の speechRecord[] から speakerPosition を識別子に Q&A ペアを抽出するレシピ。前後 1 発言だけの speechID 指定による軽量取得も記載
---

# 同一会議内の質問者 → 答弁者ペア抽出

## 目的

`meeting` 全文から、質問者（議員）→ 答弁者（大臣等、`speakerPosition` で識別）の隣接ペアを抽出する。委員会審議の Q&A 構造を可視化するときに有用。

## スニペット

```bash
# Step 1: 会議全文取得
meetingJson=$(bash scripts/fetch-meeting.sh 121405254X00220241004)

# Step 2: speakerPosition が空でない発言（答弁者）を探し、直前の発言（質問者）とペア化
echo "$meetingJson" \
  | jq '.meetingRecord[0].speechRecord as $r
      | range(1; $r | length) as $i
      | select($r[$i].speakerPosition != null and $r[$i-1].speakerPosition == null)
      | {
          speechOrder: $r[$i-1].speechOrder,
          questioner: $r[$i-1].speaker,
          respondent: "\($r[$i].speaker)(\($r[$i].speakerPosition))",
          qExcerpt: ($r[$i-1].speech[0:100])
        }'
```

## 補足

- `speakerPosition` は答弁者（内閣総理大臣・各省大臣・参考人等）に設定される
- 議員（質問者）の `speakerPosition` は通常 `null`（API の実測値。空文字 `""` ではなく `null` が返る）。上記 `jq` は `== ""` ではなく `== null` で判定している（空文字判定では取りこぼす）
- `.speech[0:100]` は `jq` の文字列スライス。本文が 100 文字未満でも安全に切り出せる（末尾まで返る）
- 「直前の発言が議員、現在の発言が答弁者」を Q→A ペアの近似として扱う簡易ヒューリスティック

## 隣接 1 発言だけの軽量取得（会議全文不要）

特定発言（例: `issueID=119014370X00520160322`, `speechOrder=212`）の直前・直後 1 件だけを確認したい場合は、会議全文（`fetch-meeting.sh`、数百 KB〜MB 規模）を取得せず、raw curl で `GET /api/speech` を直接呼び出す。wrapper は `speechID` / `issueID` の指定に非対応。

### 方法 A: `speechID` を直接指定（推奨）

`speechID` は `<issueID>_<speechOrder 3 桁ゼロ埋め>` 形式（例: `speechOrder=9` なら `_009`、`0` なら `_000`）。

```bash
# 例: speechOrder=212 の直前（211）を 1 件だけ取得
issueID='119014370X00520160322'
targetOrder=211
speechID=$(printf '%s_%03d' "$issueID" "$targetOrder")

curl -s "https://kokkai.ndl.go.jp/api/speech?speechID=${speechID}&recordPacking=json" \
  | jq '{numberOfRecords, numberOfReturn, startRecord, speech: (.speechRecord[0] | {speechID, speechOrder, speaker})}'
```

実測結果（2026-12-27 確認）: `numberOfRecords: 1`、`numberOfReturn: 1`、`startRecord: 1`、`speechRecord[0]` に `speechID: "119014370X00520160322_211"` / `speechOrder: 211` / `speaker: "平野達男"` が返る。

### 方法 B: `issueID` + `startRecord` 指定（1 ずれの注意点）

`issueID` に `startRecord` と `maximumRecords=1` を組み合わせて位置指定することもできる。

```bash
# speechOrder=211 を取得するため startRecord=212 を指定
curl -s 'https://kokkai.ndl.go.jp/api/speech?issueID=119014370X00520160322&startRecord=212&maximumRecords=1&recordPacking=json' \
  | jq '{numberOfRecords, numberOfReturn, startRecord, speech: (.speechRecord[0] | {speechID, speechOrder, speaker})}'
```

実測結果（2026-12-27 確認）: `numberOfRecords: 217`、`numberOfReturn: 1`、`startRecord: 212`、`speechRecord[0]` に `speechID: "119014370X00520160322_211"` / `speechOrder: 211` / `speaker: "平野達男"` が返る。

**注意点**: `speechOrder=0`（`会議録情報`）が先頭（`startRecord=1`）に入るため、`startRecord` と `speechOrder` が 1 ずれる。`speechOrder=N` を取るときに `startRecord=N` とすると 1 つ前の発言が返る（`speechOrder=N` を取るなら `startRecord=$((N + 1))`）。位置計算の誤りを防ぐため、通常は方法 A（`speechID` 直接指定）を使う。

## 関連

- [recipes 索引](../recipes.md)
- [response-format.md](../response-format.md)
- [scripts/README.md](../../scripts/README.md)
