# AI Evolution Loop - コーディングルール自動学習システム

> Claude Code のスラッシュコマンドで、3つの学習ソースから継続的に学習するシステム

[![Claude Code](https://img.shields.io/badge/Claude%20Code-Ready-brightgreen)](https://claude.ai/code)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🎯 概要

AI Evolution Loop は、**Claude Code のスラッシュコマンド**を使って、開発中の様々な学習ソースから自動的にコーディングルールを蓄積するシステムです。

### 3つの学習ソース

| コマンド | 学習ソース | タイミング | 学べる内容 |
|---------|-----------|-----------|-----------|
| `/pr-prep` | Git コミット履歴 | PR作成前 | 過去のエラー修正パターン |
| `/auto-learn` | テスト実行結果 | 開発中 | 実装時のエラーと解決策 |
| `/pr-review-learn` | PRレビューコメント | PRマージ後 | 人間の知見とベストプラクティス |

すべての学習内容は `CLAUDE.md` に自動記録され、次回のコード生成時に自動的に参照されます。

---

## 🚀 クイックスタート

### 1. リポジトリをクローン

```bash
git clone https://github.com/khatsuse/ai-evolution-loop.git
cd ai-evolution-loop
```

### 2. プロジェクトにコピー

開発中のプロジェクトに `.claude/` ディレクトリと `CLAUDE.md` をコピー:

```bash
# 開発プロジェクトのルートディレクトリで
cp -r /path/to/ai-evolution-loop/.claude .
cp /path/to/ai-evolution-loop/CLAUDE.md .
```

### 3. 使い始める

Claude Code を起動して、スラッシュコマンドを実行:

```bash
# PR前にコミット履歴から学習
/pr-prep

# 開発中に Issue から実装と学習
/auto-learn "ユーザープロフィール画面を追加"

# PRマージ後にレビューから学習
/pr-review-learn
```

---

## 📚 スラッシュコマンド

### `/pr-prep` - PR前の自動ルール記録

**目的**: 前回のPR以降に発生したエラーを分析し、ルールとして記録

```bash
# PRを作成する前に実行
/pr-prep
```

**動作**:
1. Git コミット履歴から "fix", "bug", "error" などのキーワードを検索
2. 各エラー修正のdiffを分析
3. 何が問題で、どう解決したか、今後どうするかを `CLAUDE.md` に記録

---

### `/auto-learn` - Issue実装と学習ループ

**目的**: Issue内容から実装し、テスト→エラー→修正→学習のループを実行（最大3回）

```bash
# Issue内容を渡して実行
/auto-learn "ユーザープロフィール画面を追加"
```

**動作**:
1. 既存のコードスタイルと `CLAUDE.md` のルールに従ってコード生成
2. テスト実行（npm test, yarn test など）
3. エラーが発生した場合、分析して修正
4. 新しい学びを `CLAUDE.md` にルールとして記録

**重要**: Claude Code は既にコードベース全体を理解しているため、**一発で動く可能性が高い**（「エラー前提」ではなく「改善重視」）

---

### `/pr-review-learn` - PRレビューから学習

**目的**: PRのレビューコメントを分析し、人間の知見をルールとして記録

```bash
# 現在のブランチのPRから学習
/pr-review-learn

# 特定のPR番号を指定
/pr-review-learn 123
```

**動作**:
1. GitHub CLI (`gh`) でレビューコメントを取得
2. 学習価値の高いコメントを自動判定（セキュリティ、パフォーマンス、ベストプラクティスなど）
3. レビュアーの視点と改善提案を `CLAUDE.md` にルールとして記録

**前提条件**: GitHub CLI (`gh`) がインストール済みで、ログイン済みであること

---

## 🔄 推奨ワークフロー

完全な学習サイクル:

```bash
# 1. PR前: コミット履歴から学習
/pr-prep

# 2. 前回PRのレビューから学習
/pr-review-learn

# 3. 開発中: 新機能実装と学習
/auto-learn "Issue内容"

# 4. PR作成 & レビューを受ける
# ...

# 5. PRマージ後: 今回のレビューから学習
/pr-review-learn

# 6. 次の開発サイクルへ
```

---

## 📝 学習ルールの形式

`CLAUDE.md` に以下の形式で自動記録されます:

```markdown
### 2025-11-03: [問題の要約]
- 問題: [何が起きたか]
- 解決: [どう修正したか]
- 今後: [次回どうするか]

**参考**: [コミットハッシュ / PR番号 / Issue内容]
```

**例**:
```markdown
### 2025-11-03: navigation.navigate()の型定義エラー
- 問題: `navigation.navigate('Profile')` で TypeScript エラー。型 'Profile' が RootStackParamList に存在しない。
- 解決: types/navigation.ts に ProfileScreenParams を追加し、RootStackParamList を更新。
- 今後: 新しい画面を追加する際は、必ず types/navigation.ts の型定義を先に更新する。

**参考**: Issue "ユーザープロフィール画面を追加"
```

---

## 📁 プロジェクト構造

```
ai-evolution-loop/
├── .claude/
│   └── commands/
│       ├── pr-prep.md              # /pr-prep の実装
│       ├── auto-learn.md           # /auto-learn の実装
│       └── pr-review-learn.md      # /pr-review-learn の実装
├── CLAUDE.md                       # 学習されたルール
├── specs/
│   └── 001-ai-evolution-loop/
│       ├── README.md               # フェーズ1の詳細説明
│       ├── vision.md               # ビジョンと目的
│       ├── spec.md                 # 技術仕様書
│       ├── implementation.md       # 実装方針の詳細
│       ├── quickstart.md           # クイックスタート
│       ├── decisions/              # 意思決定記録（ADR）
│       └── archived/               # 完了または古い仕様
├── package.json
└── README.md                       # このファイル
```

---

## 💡 特徴

### ✅ Claude Code の強み

- **既存コード完全理解**: Claude Code は既にプロジェクト全体を理解している
- **一発で動く**: エラー前提ではなく、最初から正しいコードを生成
- **シンプル**: Markdownファイルだけで動作（依存関係ゼロ）
- **標準準拠**: `CLAUDE.md` を使用（Claude Code の推奨形式）

### ✅ 3つの学習ソース

- **コミット履歴**: 過去のエラー修正パターンから学ぶ
- **テスト結果**: 実装中のエラーから学ぶ
- **レビューコメント**: 人間の知見とベストプラクティスから学ぶ

### ✅ 継続的改善

- 学習したルールは自動的に次回の実装で参照される
- 同じエラーを繰り返さない
- チーム全体の知識を蓄積

---

## 🛠️ 必要なツール

### Claude Code
- [Claude Code](https://claude.ai/code) をインストール
- プロジェクトで Claude Code を起動

### GitHub CLI (pr-review-learn 用)
```bash
# インストール
# macOS
brew install gh

# Windows
winget install GitHub.cli

# Linux
# https://github.com/cli/cli#installation

# ログイン
gh auth login
```

---

## 📖 詳細ドキュメント

詳細な情報は以下のドキュメントを参照してください:

- [📘 Phase 1 詳細](./specs/001-ai-evolution-loop/README.md) - フォルダ全体の説明とガイド
- [🎯 ビジョン](./specs/001-ai-evolution-loop/vision.md) - なぜこのシステムを作るのか
- [📋 技術仕様](./specs/001-ai-evolution-loop/spec.md) - 技術的な要件と制約
- [🔧 実装方針](./specs/001-ai-evolution-loop/implementation.md) - 3つのコマンドの詳細と今後の拡張
- [⚡ クイックスタート](./specs/001-ai-evolution-loop/quickstart.md) - 5分で始めるガイド

---

## 🚧 今後の拡張（Phase 2）

Phase 2 での改善候補（詳細は [implementation.md](./specs/001-ai-evolution-loop/implementation.md#今後の拡張phase-2での改善候補) を参照）:

1. **高優先度**:
   - ルールのカテゴリ分けと自動分類
   - 重複・競合チェックの強化

2. **中優先度**:
   - コーディング以外のルール対応（ドキュメント、フォルダ構成など）

3. **低優先度**:
   - ルールの有効性追跡
   - チーム間でのルール共有

---

## 🤝 コントリビューション

コントリビューションを歓迎します！

1. このリポジトリをフォーク
2. フィーチャーブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

---

## 📄 ライセンス

MIT License - 詳細は [LICENSE](LICENSE) を参照してください。

---

## 👤 作者

**Koichiro Hatsuse**
- Email: khatsuse@iyell.jp
- GitHub: [@khatsuse](https://github.com/khatsuse)

---

## 🙏 謝辞

このプロジェクトは [Claude Code](https://claude.ai/code) の強力な機能の上に構築されています。

---

**Phase 1 完成！次は Phase 2（より高度な機能）へ**

詳細は `specs/001-ai-evolution-loop/` を参照してください。
