# 実装計画: コーディングルール自動学習システム (Phase 1)

**ブランチ**: `001-ai-evolution-loop` | **日付**: 2025-11-03 | **仕様**: [spec.md](./spec.md)

## 概要

既に手動で実施しているプロセスを自動化します:
1. Issue内容を入力
2. Claude Code APIでコード生成（既存の`.claude/coding-rules.md`を参照）
3. テスト実行
4. エラーがあれば分析・修正（最大3回リトライ）
5. エラーと解決策を`.claude/coding-rules.md`に自動追記

**実装時間**: 2-4時間
**技術スタック**: Node.js/TypeScript、Anthropic SDK、シンプルなCLIスクリプト

## 技術的コンテキスト

**言語/バージョン**: TypeScript 5.x + Node.js 18+
**主要な依存関係**: `@anthropic-ai/sdk` (Claude API SDK) のみ
**ストレージ**: `.claude/coding-rules.md` (既存ファイル、追記のみ)
**テスト**: 既存プロジェクトのテストコマンド（例: `npm test`）を実行
**ターゲットプラットフォーム**: Node.js 18+ (ローカル開発環境)
**プロジェクトタイプ**: single (シンプルなCLIスクリプト)
**パフォーマンス目標**:
- コード生成: 10-30秒/回
- 修正リトライ: 最大3回、各10-30秒
- 合計処理時間: 1-2分以内（3回リトライ含む）
**制約**:
- Claude API使用量: 1サイクルあたり約$0.15（50回API呼び出し想定）
- `.claude/coding-rules.md`のサイズ制限なし（Phase 1では対応不要）
- 同時実行不可（Phase 1では1件ずつ順次処理）
**スコープ**:
- React Nativeプロジェクト向けコード生成
- TypeScript/React Nativeコードのみ対応
- エラー分析と修正提案の自動化
- `.claude/coding-rules.md`への自動追記

## Constitution Check

*注: `.specify/memory/constitution.md`が未作成のため、このセクションはスキップします。*

**Phase 1の設計原則**:
- ✅ **シンプルさ優先**: 外部依存を最小化（Claude API SDKのみ）
- ✅ **既存ファイル活用**: `.claude/coding-rules.md`をそのまま使用
- ✅ **段階的実装**: Phase 1は最小限、Phase 2で拡張
- ✅ **測定可能な成果**: 実装時間2-4時間、自動追記率100%

## プロジェクト構造

### ドキュメント（この機能）

```text
specs/001-ai-evolution-loop/
├── spec.md              # 機能仕様書
├── vision.md            # 長期ビジョン（Phase 2以降）
├── plan.md              # この実装計画
├── research.md          # Phase 0 リサーチ結果（次のセクションで生成）
├── quickstart.md        # Phase 1 クイックスタート（次のセクションで生成）
└── checklists/
    └── requirements.md  # 仕様品質チェックリスト
```

### ソースコード（リポジトリルート）

```text
ai-evolution-loop/
├── src/
│   └── auto-fix.ts          # メインスクリプト（100-200行）
├── package.json             # プロジェクト設定、npm scriptsで`auto-fix`を定義
├── tsconfig.json            # TypeScript設定
├── .env.example             # 環境変数テンプレート（ANTHROPIC_API_KEY）
└── README.md                # 使用方法
```

**構造の決定**: Phase 1は最小実装のため、単一のTypeScriptファイル（`src/auto-fix.ts`）のみで実装します。複雑なディレクトリ構造は不要です。

## 複雑性の追跡

> Phase 1は最小実装のため、Constitution違反はありません。

**Phase 1の設計判断**:
- 単一ファイル実装: 100-200行で完結するため、モジュール分割不要
- 外部DB不使用: `.claude/coding-rules.md`で十分
- フレームワーク不使用: LangGraph等は不要、シンプルなNode.jsスクリプト

---

# Phase 0: リサーチと設計判断

## リサーチタスク

### 1. Anthropic SDK の Messages API 使用方法

**判断事項**: Claude Code APIで自然言語からコード生成する方法

**リサーチ結果** (Context7から取得):

**基本的な使用パターン**:
```typescript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY
});

const message = await client.messages.create({
  model: 'claude-sonnet-4-5-20250929',
  max_tokens: 4096,
  messages: [
    {
      role: 'user',
      content: 'Issue内容とcoding-rulesをここに含める'
    }
  ]
});
```

**エラーハンドリング**:
```typescript
.catch(async (err) => {
  if (err instanceof Anthropic.APIError) {
    console.log(err.status);
    console.log(err.name);
    console.log(err.headers);
  } else {
    throw err;
  }
});
```

**決定**:
- Messages APIを使用してコード生成と修正を実行
- エラーはAPI障害とロジックエラーを区別してハンドリング
- `claude-sonnet-4-5-20250929`モデルを使用

### 2. TypeScript + Node.js プロジェクトのセットアップ

**判断事項**: 最小限の依存関係でTypeScriptプロジェクトを構成

**決定**:
```json
{
  "dependencies": {
    "@anthropic-ai/sdk": "^0.27.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "@types/node": "^20.0.0",
    "tsx": "^4.7.0"
  },
  "scripts": {
    "auto-fix": "tsx src/auto-fix.ts"
  }
}
```

- `tsx`: TypeScriptを直接実行（ビルド不要で高速）
- `@types/node`: Node.js型定義
- 最小限の依存関係のみ

### 3. ファイル読み書きとMarkdown追記

**判断事項**: `.claude/coding-rules.md`の読み込みと追記方法

**決定**:
```typescript
import { readFileSync, appendFileSync } from 'fs';

// 既存ルールの読み込み
const rules = readFileSync('.claude/coding-rules.md', 'utf-8');

// 新しいルールの追記
const newRule = `
### ${new Date().toISOString().split('T')[0]}: ${problemSummary}
- 問題: ${problem}
- 解決: ${solution}
- 今後: ${prevention}
`;
appendFileSync('.claude/coding-rules.md', newRule);
```

### 4. テストコマンドの実行と結果取得

**判断事項**: プロジェクトのテストコマンドを実行してエラーを取得

**決定**:
```typescript
import { execSync } from 'child_process';

try {
  const output = execSync('npm test', {
    encoding: 'utf-8',
    stdio: 'pipe'
  });
  console.log('✅ テスト成功');
} catch (error: any) {
  // error.stdout, error.stderr にエラー詳細が含まれる
  const errorOutput = error.stderr || error.stdout;
  console.log('❌ テスト失敗:', errorOutput);
}
```

---

# Phase 1: 実装詳細

## データモデル

Phase 1では複雑なデータモデルは不要です。以下のシンプルな型定義のみを使用します:

```typescript
// src/auto-fix.ts 内の型定義

interface AutoFixOptions {
  issueContent: string;          // Issue内容（コマンドライン引数）
  maxRetries: number;            // 最大リトライ回数（固定: 3）
  testCommand: string;           // テストコマンド（例: 'npm test'）
  rulesFile: string;             // ルールファイルパス（固定: '.claude/coding-rules.md'）
}

interface GenerationResult {
  code: string;                  // 生成されたコード
  explanation: string;           // 生成の説明
}

interface TestResult {
  success: boolean;              // テスト成功/失敗
  output: string;                // テスト出力（成功時）
  error: string;                 // エラーメッセージ（失敗時）
}

interface ErrorAnalysis {
  problemSummary: string;        // 問題の要約（1行）
  problem: string;               // 問題の詳細
  solution: string;              // 解決方法
  prevention: string;            // 再発防止策
}
```

## API契約

Phase 1はCLIツールのため、外部APIは提供しません。Claude API SDKを**消費**するのみです。

### 使用するClaude API

**Messages API** (Anthropic SDK):
```typescript
POST https://api.anthropic.com/v1/messages

Request:
{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 4096,
  "messages": [
    {
      "role": "user",
      "content": "..."
    }
  ]
}

Response:
{
  "id": "msg_...",
  "content": [
    {
      "type": "text",
      "text": "生成されたコード..."
    }
  ],
  "model": "claude-sonnet-4-5-20250929",
  "stop_reason": "end_turn"
}
```

## 実装ワークフロー

### メインフロー（src/auto-fix.ts）- 既存コード理解機能付き

```typescript
async function autoFix(issueContent: string): Promise<void> {
  console.log('🚀 コーディングルール自動学習システム Phase 1');
  console.log('Issue内容:', issueContent);

  // 1. プロジェクトコンテキストを収集（既存コード読み込み）
  console.log('\n📂 プロジェクト構造を分析中...');
  const projectContext = gatherProjectContext();
  // - package.json、tsconfig.json を読む
  // - src/ 配下のファイル構造を取得
  // - 既存の screens, components を参考として読み込み（最大5ファイル）

  // 2. 既存ルールを読み込む
  console.log('\n📖 既存のコーディングルールを読み込み中...');
  const rules = readRulesFile();

  // 3. コード生成（既存プロジェクト構造を考慮）
  console.log('\n🤖 コード生成中...');
  let code = await generateCode(issueContent, rules, projectContext);

  // 3. テスト実行とリトライループ
  let attempts = 0;
  const maxRetries = 3;

  while (attempts < maxRetries) {
    attempts++;
    console.log(`\n🧪 テスト実行中 (${attempts}/${maxRetries})...`);

    const testResult = runTests();

    if (testResult.success) {
      console.log('✅ テスト成功！');
      return;
    }

    console.log(`❌ テスト失敗 (${attempts}回目)`);

    if (attempts >= maxRetries) {
      console.error('\n⚠️  3回リトライしましたが失敗しました。手動で確認してください。');
      console.error('エラー履歴:');
      // エラー詳細を表示
      return;
    }

    // 4. エラー分析と修正
    console.log('\n🔍 エラーを分析中...');
    const analysis = await analyzeError(testResult.error, code, rules);

    // 5. ルール記録
    console.log('\n📝 新しいルールを記録中...');
    recordRule(analysis);

    // 6. コード修正
    console.log('\n🔧 コードを修正中...');
    code = await fixCode(code, analysis);
  }
}

// エントリーポイント
const issueContent = process.argv[2];
if (!issueContent) {
  console.error('使用方法: npm run auto-fix "<issue内容>"');
  process.exit(1);
}

autoFix(issueContent);
```

### 主要関数の実装

```typescript
// 1. ルール読み込み
function readRulesFile(): string {
  try {
    return readFileSync('.claude/coding-rules.md', 'utf-8');
  } catch (error) {
    return '# コーディングルール\n\n（まだルールがありません）\n';
  }
}

// 2. コード生成
async function generateCode(issueContent: string, rules: string): Promise<string> {
  const client = new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY
  });

  const message = await client.messages.create({
    model: 'claude-sonnet-4-5-20250929',
    max_tokens: 4096,
    messages: [{
      role: 'user',
      content: `
あなたはReact Native (TypeScript) の開発者です。以下のIssue内容に基づいてコードを生成してください。

【Issue内容】
${issueContent}

【既存のコーディングルール】
過去のエラーから学んだルールです。必ずこれらに従ってください:
${rules}

【要求】
- TypeScript/React Nativeのコードを生成
- 既存のルールに必ず従う
- テストも含める
- コードのみを出力（説明不要）
`
    }]
  });

  return message.content[0].text;
}

// 3. テスト実行
function runTests(): TestResult {
  try {
    const output = execSync('npm test', {
      encoding: 'utf-8',
      stdio: 'pipe'
    });
    return { success: true, output, error: '' };
  } catch (error: any) {
    const errorOutput = error.stderr || error.stdout || '';
    return { success: false, output: '', error: errorOutput };
  }
}

// 4. エラー分析
async function analyzeError(
  errorOutput: string,
  code: string,
  rules: string
): Promise<ErrorAnalysis> {
  const client = new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY
  });

  const message = await client.messages.create({
    model: 'claude-sonnet-4-5-20250929',
    max_tokens: 2048,
    messages: [{
      role: 'user',
      content: `
以下のエラーを分析して、JSON形式で応答してください。

【エラー内容】
${errorOutput}

【生成されたコード】
${code}

【既存のルール】
${rules}

【要求するJSON形式】
{
  "problemSummary": "問題の1行要約",
  "problem": "何が起きたか（詳細）",
  "solution": "どう修正したか",
  "prevention": "次回どうするか（ルールとして記録）"
}
`
    }]
  });

  return JSON.parse(message.content[0].text);
}

// 5. ルール記録
function recordRule(analysis: ErrorAnalysis): void {
  const date = new Date().toISOString().split('T')[0];
  const newRule = `
### ${date}: ${analysis.problemSummary}
- 問題: ${analysis.problem}
- 解決: ${analysis.solution}
- 今後: ${analysis.prevention}
`;

  appendFileSync('.claude/coding-rules.md', newRule);
  console.log('✅ ルールを記録しました');
}

// 6. コード修正
async function fixCode(
  originalCode: string,
  analysis: ErrorAnalysis
): Promise<string> {
  const client = new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY
  });

  const message = await client.messages.create({
    model: 'claude-sonnet-4-5-20250929',
    max_tokens: 4096,
    messages: [{
      role: 'user',
      content: `
以下のコードにエラーがあります。修正してください。

【元のコード】
${originalCode}

【エラー分析】
問題: ${analysis.problem}
解決方法: ${analysis.solution}
再発防止策: ${analysis.prevention}

【要求】
- 修正されたコードのみを出力（説明不要）
- 再発防止策を必ず適用
`
    }]
  });

  return message.content[0].text;
}
```

---

# 複数プロジェクトでの使用方法

## Phase 1の使用方法

Phase 1では2つの使用方法をサポートします：

### 方法A: 単一プロジェクトで使用（初期検証用）

**対象**: 最初の1つのReact Nativeプロジェクトで効果を検証

**実行方法**:
```bash
# React Nativeプロジェクトのディレクトリで実行
cd /path/to/react-native-project
npx tsx /path/to/ai-evolution-loop/src/auto-fix.ts "Issue内容"
```

**動作**:
- React Nativeプロジェクトの `npm test` が実行される
- React Nativeプロジェクトの `.claude/coding-rules.md` にルールが記録される
- 生成されたコードはReact Nativeプロジェクトに配置される
- API Keyは `ai-evolution-loop/.env` から読み込まれる

**メリット**:
- セットアップが簡単
- 効果を検証してから次に進める
- 失敗しても影響範囲が限定的

---

### 方法B: 複数プロジェクトで使用（効果確認後）

**対象**: 効果が確認できたら、すべてのプロジェクトで使用

**セットアップ**:
```bash
# 1. ai-evolution-loopをグローバルにリンク
cd /path/to/ai-evolution-loop
npm link

# 2. 任意のプロジェクトで実行可能になる
cd /path/to/any-project
auto-fix "Issue内容"
```

**動作**:
- 各プロジェクトの `npm test` が実行される
- 各プロジェクトの `.claude/coding-rules.md` に個別にルールが蓄積
- プロジェクトごとに独立した学習が進む
- API Keyは共通（`ai-evolution-loop/.env`）

**メリット**:
- 🚀 どのディレクトリからでも `auto-fix` コマンドが使える
- 📁 各プロジェクトで独立した学習が進む
- ⚡ パスを指定する必要がない
- 🔧 API Keyの管理が一元化される

**実装方法**:

`package.json` に `bin` フィールドを追加：
```json
{
  "name": "ai-evolution-loop",
  "bin": {
    "auto-fix": "./src/auto-fix.ts"
  }
}
```

`src/auto-fix.ts` の先頭に shebang を追加：
```typescript
#!/usr/bin/env node
```

**検証**:
```bash
# プロジェクト1
cd /path/to/project1
auto-fix "ユーザープロフィール画面を追加"
cat .claude/coding-rules.md  # プロジェクト1のルールを確認

# プロジェクト2
cd /path/to/project2
auto-fix "設定画面を追加"
cat .claude/coding-rules.md  # プロジェクト2のルールを確認（独立）
```

---

## 推奨される段階的展開

1. **Phase 1 初期（1週間）**: 方法A（単一プロジェクト）
   - 友人との協業React Nativeプロジェクトで検証
   - 効果を測定（エラー減少率、時間短縮）
   - 問題点を洗い出し

2. **Phase 1 拡張（効果確認後）**: 方法B（複数プロジェクト）
   - `npm link` でグローバルインストール
   - すべてのReact Nativeプロジェクトで使用開始
   - プロジェクトごとの学習効果を確認

3. **Phase 1.5（2週間後）**: GitHub Actions統合
   - 手動で価値が確認できたら自動化
   - Issue → PR自動作成
   - チーム全体で使える

---

# Phase 1.5: GitHub Actions統合（Phase 1完了後、追加2時間）

Phase 1が成功し、手動コマンドで価値が確認できたら、GitHub Actions統合を追加します。

## 目的

**手動プロセス**:
```
GitHub Issueを見る → Issue内容をコピー → ローカルでコマンド実行 → 結果を確認 → コミット
```

**自動化後**:
```
GitHub Issue作成 → GitHub Actions自動起動 → コード生成 → PR自動作成 → レビュー
```

## 実装内容

### 1. GitHub Actions ワークフロー作成

**ファイル**: `.github/workflows/auto-fix-from-issue.yml`

```yaml
name: Auto Fix from Issue

on:
  issues:
    types: [opened, labeled]
  workflow_dispatch:  # 手動トリガーも可能

jobs:
  auto-fix:
    # ラベル "auto-fix" が付いた Issue のみ実行
    if: contains(github.event.issue.labels.*.name, 'auto-fix')

    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run auto-fix
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # Issue本文を取得して実行
          npm run auto-fix "${{ github.event.issue.body }}"

      - name: Create Pull Request
        uses: peter-evans/create-pull-request@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          commit-message: "Auto-fix: ${{ github.event.issue.title }}"
          title: "Auto-fix: ${{ github.event.issue.title }}"
          body: |
            ## Auto-generated from Issue #${{ github.event.issue.number }}

            **Issue内容**: ${{ github.event.issue.title }}

            このPRは自動生成されました。以下を確認してください:
            - 生成されたコード
            - テスト結果
            - `.claude/coding-rules.md`への追記内容

            問題がなければマージしてください。
          branch: auto-fix/issue-${{ github.event.issue.number }}
          labels: auto-fix, automated-pr
```

### 2. セキュリティ設定

**GitHub Secrets に API Key を登録**:
1. GitHubリポジトリ → Settings → Secrets and variables → Actions
2. `New repository secret`をクリック
3. Name: `ANTHROPIC_API_KEY`
4. Value: あなたのAnthropic API Key
5. `Add secret`

### 3. 使用方法

#### トリガー方法A: Issue作成時に自動実行

1. GitHub Issueを作成
2. ラベル `auto-fix` を追加
3. GitHub Actionsが自動起動
4. 数分後、PRが自動作成される

#### トリガー方法B: 既存Issueから手動実行

1. GitHub Issueを開く
2. Actionsタブ → "Auto Fix from Issue"
3. "Run workflow"をクリック
4. PRが自動作成される

### 4. エラーハンドリング

**GitHub Actions でエラーが起きた場合**:
- Issueにコメント追加
- 開発者にメンション
- ローカルでのマニュアル実行を促す

```yaml
- name: Comment on failure
  if: failure()
  uses: actions/github-script@v7
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: '⚠️ Auto-fix が失敗しました。ローカルで手動実行してください:\n```bash\nnpm run auto-fix "${{ github.event.issue.body }}"\n```'
      })
```

## Phase 1.5 完了の検証基準

- [ ] Issue作成 → PR自動作成が動作するか？
- [ ] 生成されたコードがPRに含まれるか？
- [ ] `.claude/coding-rules.md`の変更がPRに含まれるか？
- [ ] エラー時に適切にIssueコメントされるか？
- [ ] チームメンバーが使えるか？

## Phase 1.5 の追加実装時間

- GitHub Actions YAML作成: 30分
- セキュリティ設定: 15分
- テスト・デバッグ: 1時間
- ドキュメント更新: 15分

**合計**: 約2時間

---

# Phase 2: 汎用化への展開（vision.mdを参照）

Phase 1 + Phase 1.5が成功した場合、以下の拡張を検討:

## Phase 2への拡張計画

1. **汎用化**: パターンを抽出し、コーディング以外にも適用
   - マーケティング: キャンペーン実施 → 効果測定 → 学習
   - 財務: コスト削減 → 実績比較 → 学習

2. **ルール検索最適化**: ベクトル埋め込みで類似ルール検索
   - `.claude/coding-rules.md`が巨大化したら導入
   - Pinecone/Weaviate等のベクトルDB

3. **マルチドメイン統合**: LangGraphで複数領域を統合
   - コーディング + マーケティング + 財務を統合
   - 領域間で学習を共有

## Phase 1完了の検証基準

- [ ] 実装時間が2-4時間以内だったか？
- [ ] `npm run auto-fix "<issue内容>"`コマンドが動作するか？
- [ ] `.claude/coding-rules.md`への自動追記が機能するか？
- [ ] 3回リトライ後にエスカレーションするか？
- [ ] 同じエラーが2回目で減少するか？

**すべて✅なら Phase 1.5 へ**

## Phase 1.5完了の検証基準

- [ ] Issue → PR自動作成が動作するか？
- [ ] チームメンバーが問題なく使えるか？
- [ ] 1週間の運用で大きな問題がないか？

**すべて✅なら Phase 2（汎用化）へ**

---

# 実装チェックリスト

## 環境セットアップ
- [ ] Node.js 18+ インストール確認
- [ ] `ANTHROPIC_API_KEY`環境変数を設定
- [ ] プロジェクトディレクトリ作成

## ファイル作成
- [ ] `package.json`作成（依存関係定義）
- [ ] `tsconfig.json`作成（TypeScript設定）
- [ ] `src/auto-fix.ts`作成（メインスクリプト）
- [ ] `.env.example`作成（環境変数テンプレート）
- [ ] `README.md`作成（使用方法）

## 実装
- [ ] Anthropic SDK統合
- [ ] ルールファイル読み込み機能
- [ ] コード生成機能
- [ ] テスト実行機能
- [ ] エラー分析機能
- [ ] ルール記録機能
- [ ] コード修正機能
- [ ] リトライループ実装
- [ ] エスカレーション処理

## テスト
- [ ] 正常系: Issue → コード生成 → テスト成功
- [ ] エラー系: テスト失敗 → 修正 → 成功
- [ ] リトライ系: 3回失敗でエスカレーション
- [ ] ルール記録: `.claude/coding-rules.md`に正しく追記

## ドキュメント
- [ ] README.md更新（インストール手順、使用方法）
- [ ] quickstart.md作成（5分で始められるガイド）

---

**実装開始準備完了。次のコマンドでタスク分解へ進めます: `/speckit.tasks`**
