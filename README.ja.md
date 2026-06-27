<div align="center">

# Ultimate Humanizer

**Claude Code、Open Code、Hermes Agent向けの、最も包括的なAIスラップ対策スキル。**

![Version](https://img.shields.io/badge/version-0.3.0-8B5CF6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)
![Patterns](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)
![Agents](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)

> 5つのオープンソースプロジェクトのベストを統合: **blader/humanizer**、**stop-slop**、**Lynote.ai humanize-text**、**Humanizer-zh**、**hallmark**。
> 57以上の生パターンを**50のユニークなパターン**に統合し、優先順位付け、2パス自己監査、定量化された5次元スコアリングを実現。
> フランス語に最適化。`--learn` でオプトインの学習機能。

</div>

**言語** : **日本語** | [English](README.md) | [Français](README.fr.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## できること

1つのコマンドで、あらゆるテキストから**AIの筆跡パターンを検出して除去**し、本物の人間らしい文章に置き換えます。単なる「クリーニング」ではなく、**声色、リズム、意図的な不完全さ**を追加します。

このスキルは**あらゆる言語**で動作します。フランス語は最も豊富なパターンライブラリ（専用フレーズカタログ）を持ちます。英語も十分にカバーされています（P41-P50＋パターン適応）。その他の言語はユニバーサルコンセプトを介して動作します。

## 主な機能

| 機能 | 意味 |
|---------|---------------|
| **50パターン** | 40のコンテンツ/スタイル + 4つの書き出し＆つなぎ + 6 Googleスパムプロテクション。重複なし。それぞれに優先順位あり。 |
| **2パス処理** | パス1：検出して書き換え。パス2：自己監査してスコアリング。ループしません。 |
| **5次元スコアリング** | 直接性、リズム、信頼性、真正性、密度 — 各1〜10で客観的検証カウンター付き。閾値：>35/50。 |
| **オプトイン学習** | デフォルトで無効（副作用ゼロ）。`--learn` を使用すると、スキルがパターン外の繰り返し表現を `evolution/log.md` に記録し、`evolution/proposals.md` への候補として提案。 |
| **ボイスキャリブレーション** | `--voice`であなたの文章を2〜3段落提供。スキルが文章長、語彙レベル、口癖を分析し、あなたの声を再現。 |
| **保護ルール** | コード、数字、名前、引用、マークダウン構造は絶対に変更しません。プロンプトインジェクション防止の迂回防止機能付き。 |
| **ドライラン** | `--dry-run`でテキストに触れずに検出パターンを一覧表示。 |
| **エラーハンドリング** | 空テキスト、純粋なコード、または10語未満は検出してそのままにします。 |
| **誤検出防止** | 弱いパターンのみ（カギ括弧、孤立した追従調、タイトルケース）では書き換えをトリガーしません。P20/P27/P18は弱いとマーク済み。 |
| **ユニバーサル言語** | FR、EN、DE、ES、ZH、JA、その他全てで動作。入力の言語で応答し、フランス語では応答しません。 |

## Ultimate Humanizerが他と違う理由

| 他のスキル | Ultimate Humanizer |
|-------------|-------------------|
| 優先順位なしでパターンを羅列 | **攻撃順序**を定義：P1-P5、P7、P13、P14が最優先 |
| 検証プロセスなし | **2パス自己監査**と定量化スコアリング |
| 人間のテキストも書き換える | **ゼロパターン検出**：すでに人間らしい場合は通知して停止 |
| 制限なし（無限ループ） | **厳格な停止**：最大2イテレーション、常に結果を提供 |
| 主観的スコアリング | **客観的カウンター**：「メタコメントをカウント（P31）：0 = 8-10、3+ = 1-3」 |
| 自己矛盾する | **自己一貫性**：スキル自身が実践、ファイル内にemダッシュゼロ |
| パターンが多すぎる | **クイックサマリー**：「人間が書かないもの」を10項目以上で提示 |
| コードと引用を無視する | **明示的保護ルール**：コード、数字、名前、引用を決して変更しない |
| 言語固定 | **ユニバーサル**：あらゆる言語を検出、FRが最豊富、ENも十分カバー |
| 静的 | **自動進化**：ログが時間とともに新しいパターンを提案 |

## パターン概要

### コアパターン（P1-P6）- 高優先度
P1: 重要度インフレ（「重要な役割を果たす」）  
P2: 曖昧な名前ドロップ（「Forbesで紹介されました」）  
P3: -ing分析（「象徴し...」「反映し...」）  
P4: プロモーション的表現（「例外的な」「ユニークな」）  
P5: 曖昧な帰属（「専門家は信じている」「研究によると」）  
P6: 整形された構造（「課題と展望」）

### 言語パターン（P7-P14）- P7、P13、P14は高優先度
P7: 禁止語彙（完全なリストは `references/phrases.md`）  
P8: 動詞-être回避（「〜として機能する」→「である」）  
P9: 否定の平行構造（「Xだけでなく、Yでもある」）  
P10: 3の法則（強制的な3項目リスト）  
P11: 同義語サイクリング（同じ概念を文ごとに異なる単語で表現）  
P12: 偽の範囲（尺度なしの「XからYまで」）  
P13: 二項対比（「XではなくY」- 18バリアント）  
P14: 偽の主体性（「データが教えてくれる」「市場が要求する」）

### スタイルパターン（P15-P24）
P15: Emダッシュ乱用（テキストあたり最大1つ）  
P16: 過剰な太字  
P17: インライン箇条書きタイトル  
P18: タイトルケース（英語固有）  
P19: 見出し内の絵文字  
P20: カギ括弧（単独では弱いパターン）  
P21: ハイフン付きペア（「データ駆動型」）  
P22: 同じ長さの文が3連続  
P23: 副詞乱用（`references/phrases.md`参照）  
P24: パフォーマティブな強調（「以上。」「間違いない。」）

### フィラーパターン（P25-P31）
P25: チャットボットの決まり文句（「お役に立てれば幸いです！」）  
P26: 知識カットオフの免責事項  
P27: 追従調（「素晴らしい質問です！」）  
P28: フィラー表現（「〜するために」「留意すべきは」）  
P29: 曖昧さの積み重ね（「もしかすると潜在的におそらく」）  
P30: 総花的な肯定的結論（「未来は明るい」）  
P31: メタコメンタリー（「探ってみましょう」「後述するように」）

### 高度なパターン（P32-P40）
P32: 説得力のある権威者  
P33: 修辞的な導入（「正直なところ？」「というのは...」）  
P34: 劇的な断片化  
P35: 格言的な定型（「XはYの言語である」）  
P36: 作為的なオチ  
P37: 距離を置く語り手（「これをデザインした人はいない」）  
P38: ストリップティーズ否定  
P39: 修辞的な仕掛け（「もし〜だったら？」）  
P40: 差分アンカー文章

### ユニバーサルパターン（P41-P44）
P41: 汎用的な書き出し（「今日の急速に進化する環境において」）  
P42: Not-only-but-also（「〜だけでなく〜も」）  
P43: 接続詞副詞の連続（「さらに、その上、加えて」）  
P44: フィラー告知（「〜ことに留意することが重要です」）

## Googleスパムプロテクション (P45-P50)

P45-P50はGoogle June 2026 Spam Updateからのシグナルを対象とします：キーワードスタッフィング、都市/地域スタッフィング、人工FAQ、交換可能なコンテンツ、フッターSEOダンプ、薄いアフィリエイトコンテンツ。これらはRank & RentおよびローカルSEOサイトをGoogleペナルティから保護します。

| # | パターン | 対象 |
|---|----------|------|
| P45 | キーワードスタッフィング | 段落内で同一キーワードが3x以上 |
| P46 | 都市/地域スタッフィング | ローカルコンテキストなしで5+都市を列挙 |
| P47 | 人工FAQ | キーワードを含む質問、1ページ8+ |
| P48 | 交換可能コンテンツ | 場所のみが異なるページ |
| P49 | フッターSEOダンプ | フッターに10+都市リンク |
| P50 | 薄いアフィリエイト | コピーされた商品説明、実際のレビューなし |

## 簡単な例

**Before**（AI）：*In today's rapidly evolving landscape, our platform plays a crucial role in helping businesses navigate digital transformation. Moreover, it fosters collaboration between teams. Not only does it save time, but it also reduces errors.*

**After**（人間）：*Our platform helps businesses with digital transformation. Teams collaborate better. It saves time and reduces errors.*

**除去されたパターン**: P41（汎用的な書き出し）、P1（重要度インフレ）、P7（禁止語彙）、P43（接続詞副詞の連続）、P42（Not-only-but-also）

## インストール

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
アクティベート: `/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
`SKILL.md`の内容をシステムプロンプトまたはスキル設定に追加します。

### インストール確認
```bash
ls ultimate-humanizer/
# Should show: SKILL.md, README.md, references/, evolution/
```

## 使い方

```bash
/ultimate-humanizer [人間らしくしたいテキスト]
```
または:
```
Humanize this text: [テキスト]
```

**ボイスキャリブレーション**（オプション）:
```bash
/ultimate-humanizer --voice [あなたの文章2〜3段落] -- [人間らしくしたいテキスト]
```

**ドライラン**（書き換えなしでパターンを確認）:
```bash
/ultimate-humanizer --dry-run [テキスト]
```

**結果のみ**（分析なし）:
```
Just the text: [テキスト]
```

## オプトイン学習（`--learn`）

デフォルトで無効：副作用なし、隠れたコストなし。`--learn` を追加して有効化：

1. 検出されたパターンと疑わしい表現が `evolution/log.md` に記録されます
2. 同じパターン外の表現が5回以上繰り返されると、スキルが提案します：*「[表現] が頻繁に出現し、50パターンにありません。新しいパターンにしますか？」*
3. 「はい」と答えると、候補が `evolution/proposals.md` に書き込まれます
4. 後で提案を確認し、手動で `SKILL.md` に統合します

参照ファイルは自動的には変更されません。ユーザーが決定します。

## 内容

```
ultimate-humanizer/
├── SKILL.md                     AIエージェント向けコア指示
├── README.md                    このファイル
├── references/
│   ├── phrases.md               フレーズカタログ：禁止語、主体性、対比、フィラー、副詞、書き出し
│   ├── patterns.md              50パターンの詳細なBefore/After（フランス語）
│   ├── examples.md              3つの完全な変換例と変更箇所
│   └── seo-spam.md              P45-P50が対象とするGoogleスパムシグナル
├── tests/
│   └── fixtures.md              評価セット：15のAIケース + 5の誤検出トラップ（精度/再現率測定）
├── evolution/
│   ├── log.md                   オプトインログ（--learn）、デフォルトは空
│   ├── stats.md                 オプトイン統計（--learn）
│   └── proposals.md             ユーザー承認済み候補パターン
└── LICENSE                      MIT
```

## クレジット

5つの優れたオープンソースプロジェクトから [SurDijon](https://github.com/SurDijon) が編纂:

| プロジェクト | 作者 | 使用したもの |
|---------|--------|---------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33パターン、2パス処理、ボイスキャリブレーション |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | 偽の主体性、二項対比、フレーズカタログ |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | マルチステップパイプライン、禁止語彙 |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | 5次元スコアリング、クイックチェックリスト |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | アンチパターンアプローチ、スラップテストゲート |

---

このスキルがより良いコンテンツ制作に役立つなら: **⭐ を [github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer) に残してください**。
