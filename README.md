# Lexicon Vocabulorum Inmuanorum (LVI)

淫夢語録の語源・意味・品詞・用例・言語変化を記録する、五十音順の語彙辞典です。

## GitHub Pages

このリポジトリの GitHub Pages を有効にし、公開元を `main` ブランチの `/ (root)` に設定してください。サイトの入口は `index.html` です。

## 収録方針

本編への登場は収録条件ではありません。本編に直接登場していなくても、淫夢語録として認識・使用されている表現は収録対象です。

対象には、次のような表現を含みます。

- 本編由来の語録
- 派生作品・二次創作由来の語録
- 派生したネットミーム
- 改変語録・派生表現
- 淫夢界隈で定着した定型句
- 淫夢に関連付けられて使用される表現

単に淫夢と関連付けられたことがあるだけの一般語は、実際の用法や関連性を確認して区別します。

## 言語学的な記録項目

各項目は必要に応じて記録します。

| JSON key | 内容 |
| --- | --- |
| `headword` | 見出し語 |
| `reading` | 読み（ひらがな推奨。五十音順のソートに使用） |
| `meaning` | 意味・現在の用法 |
| `partOfSpeech` | 品詞（配列） |
| `etymology` | 語源・初出 |
| `originalMeaning` | 原義 |
| `semanticChange` | 意味変化 |
| `phonologicalChange` | 音韻・表記変化 |
| `morphologicalChange` | 形態変化 |
| `syntacticChange` | 統語的変化 |
| `pragmaticChange` | 語用論的変化 |
| `examples` | 用例（配列） |
| `sources` | 出典・根拠（配列） |
| `related` | 関連語（配列） |
| `evidenceStatus` | 情報の確度 |

## データの追加

`data/entries.json` の `entries` 配列に項目を追加します。

例（形式を示すための架空データ）:

```json
{
  "headword": "見出し語",
  "reading": "みだしご",
  "meaning": "意味・現在の用法",
  "partOfSpeech": ["名詞"],
  "etymology": "語源・初出。出典を明記する。",
  "originalMeaning": "原義",
  "semanticChange": "意味の変化",
  "phonologicalChange": "音韻・表記の変化",
  "morphologicalChange": "形態の変化",
  "syntacticChange": "文中での機能の変化",
  "pragmaticChange": "使用場面・ニュアンスの変化",
  "examples": ["用例"],
  "sources": ["出典・根拠"],
  "related": ["関連語"],
  "evidenceStatus": "確認済み／伝承される説／推定／未確認"
}
```

各項目は任意です。未確認の情報を埋めるために推測を事実として書かず、未調査の項目は空欄のままにしてください。

## 構成

- `index.html`: 検索・五十音順一覧・語録詳細
- `data/entries.json`: 語録データ
- `README.md`: 運用・データ仕様

サイトはHTML/CSS/JavaScriptとJSONのみで動作し、サーバーサイド処理や外部ライブラリを必要としません。
