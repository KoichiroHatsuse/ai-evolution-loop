# クイックスタート: コーディングルール自動学習システム

**所要時間**: 5分で開始

## 前提条件

- Node.js 18以上
- Anthropic API Key（[こちらで取得](https://console.anthropic.com/)）
- React Nativeプロジェクト（既存または新規）

## 5分でセットアップ

### ステップ1: ai-evolution-loopをセットアップ (1分)

```bash
# このリポジトリのディレクトリに移動
cd ai-evolution-loop

# 依存関係をインストール
npm install
```

### ステップ2: 環境変数を設定 (1分)

```bash
# .envファイルを作成
cp .env.example .env

# エディタで.envを開き、API Keyを設定
# ANTHROPIC_API_KEY=your_api_key_here
```

### ステップ3: 最初のIssueを実行 (3分)

**方法A: 単一プロジェクトで使う場合**

```bash
# React Nativeプロジェクトのディレクトリに移動
cd /path/to/your-react-native-project

# ai-evolution-loopを実行
npx tsx /path/to/ai-evolution-loop/src/auto-fix.ts "ユーザープロフィール画面を追加したい"
```

**方法B: 複数プロジェクトで使う場合（効果確認後）**

```bash
# グローバルインストール
cd /path/to/ai-evolution-loop
npm link

# 任意のプロジェクトで実行
cd /path/to/any-react-native-project
auto-fix "ユーザープロフィール画面を追加したい"
```

**実行の様子**:
```
🚀 コーディングルール自動学習システム Phase 1
Issue内容: ユーザープロフィール画面を追加したい

📖 既存のコーディングルールを読み込み中...

🤖 コード生成中...

🧪 テスト実行中 (1/3)...
❌ テスト失敗 (1回目)

🔍 エラーを分析中...

📝 新しいルールを記録中...
✅ ルールを記録しました

🔧 コードを修正中...

🧪 テスト実行中 (2/3)...
✅ テスト成功！
```

### ステップ4: 結果を確認

```bash
# .claude/coding-rules.mdに新しいルールが追記されている
cat .claude/coding-rules.md
```

**追記されたルールの例**:
```markdown
### 2025-11-03: 型定義エラー
- 問題: navigation.navigate()の型が正しくない
- 解決: NativeStackNavigationPropを使用
- 今後: ナビゲーション関連は必ず型を明示する
```

## 次に試すこと

### 同じエラーが2回目で減るか確認

```bash
# 同じタイプの機能をもう一度実装
auto-fix "設定画面を追加したい"
# または
npx tsx /path/to/ai-evolution-loop/src/auto-fix.ts "設定画面を追加したい"
```

**期待される結果**: 1回目で発生した型定義エラーが2回目では発生しない

### 複数プロジェクトで試す（効果確認後）

```bash
# グローバルインストール
cd /path/to/ai-evolution-loop
npm link

# プロジェクト1で実行
cd /path/to/project1
auto-fix "ユーザープロフィール画面を追加"

# プロジェクト2で実行
cd /path/to/project2
auto-fix "設定画面を追加"
```

**期待される結果**: 各プロジェクトで独立した `.claude/coding-rules.md` が作成され、プロジェクトごとに学習が進む

### リトライ失敗のテスト

意図的に解決不可能な要求を試す:
```bash
npm run auto-fix "存在しないAPIを使用してデータを取得"
```

**期待される結果**: 3回リトライ後、エスカレーションメッセージが表示される

## トラブルシューティング

### エラー: "ANTHROPIC_API_KEY is not set"

**.envファイルを確認**:
```bash
cat .env
# ANTHROPIC_API_KEY=sk-ant-... が設定されているか確認
```

### エラー: "npm test: command not found"

**React Nativeプロジェクトにテストコマンドを追加**:
```json
// package.json
{
  "scripts": {
    "test": "jest" // または他のテストランナー
  }
}
```

### エラー: ".claude/coding-rules.md: No such file"

**ファイルを手動で作成**:
```bash
mkdir -p .claude
echo "# コーディングルール" > .claude/coding-rules.md
```

## カスタマイズ

### テストコマンドを変更

`src/auto-fix.ts`の中で:
```typescript
// デフォルト
const testCommand = 'npm test';

// 変更例
const testCommand = 'yarn test';
const testCommand = 'pnpm test';
```

### リトライ回数を変更

```typescript
// デフォルト
const maxRetries = 3;

// 変更例（より多くリトライ）
const maxRetries = 5;
```

## 次のステップ

### Phase 1完了後の検証（1週間）

1. **日常的に使用**: 実際のプロジェクトで毎日使ってみる
2. **効果を測定**: 同じエラーが減ったか確認
3. **チームに共有**: 友人に試してもらう

### Phase 1.5: GitHub Actions統合（効果確認後、追加2時間）

**手動で価値が確認できたら**、GitHub Actions統合を追加:

1. Issue作成 → 自動でPR作成
2. チーム全体で使える
3. 完全自動化

詳細は [plan.md の Phase 1.5](./plan.md#phase-15-github-actions統合phase-1完了後追加2時間) を参照

### Phase 2: 汎用化（Phase 1.5完了後）

効果があればマーケティング、財務等にも拡張（[vision.md](./vision.md)参照）

## よくある質問

### Q: コストはどのくらいかかる？

A: 1サイクルあたり約$0.15（50回API呼び出し想定）

### Q: 既存のcoding-rules.mdは使える？

A: はい！既に手動で記録しているルールをそのまま使用できます。

### Q: React Native以外でも使える？

A: Phase 1はReact Native特化ですが、コードを少し修正すればNext.js、Node.js等にも対応可能です。

### Q: Claude Code との違いは？

A: Claude Codeは手動操作が必要ですが、このシステムはIssue入力からルール記録まで完全自動です。

---

**問題がありましたか？** [GitHub Issues](https://github.com/your-repo/issues)で報告してください。
