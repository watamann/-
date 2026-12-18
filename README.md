# テスト

今の環境（WSL・ローカルの.env・Playwright・日付別フォルダ）を維持したまま、PR Artifactsを導入する方法です。

**GitHub ActionsやGitHub Secretsは不要です。**

## ① PR Artifactsを有効化する

GitHubのブラウザ上で以下を操作します。

1. 右上のプロフィールアイコン
2. Feature preview
3. Pull Request Artifacts
4. Enable

レビュアー側も有効化が必要です。

## ② GitHub CLIの拡張機能をインストール

WSLのターミナルで実行します。

PR Artifactsの公式拡張機能をインストール。

```bash
gh extension install github/gh-pr-artifact
```

ここまでは初回のみです。

## ③ E2Eを実行する

```bash
npm run e2e
```

以下のように結果が生成される想定です。

```text
test-results/
└── 2026-12-18_100000/
    ├── screenshot.png    ← ③
    ├── video.webm        ← ④
    ├── e2e-report.md     ← ⑤
    └── trace.zip
```

※⑤がまだ生成されていない場合は、生成処理の追加が必要です。

## ④ PR Artifactsに投稿する

例えばPR番号が123の場合、フロントのリポジトリ直下で実行します。

```bash
DIR="test-results/2026-12-18_100000"

gh pr-artifact publish 123 \
  --name e2e-report \
  --body-file "$DIR/e2e-report.md" \
  --attach "$DIR/screenshot.png" \
  --attach "$DIR/video.webm"
```

| 設定 | 意味 |
|---|---|
| 123 | PR番号 |
| --name | Artifactsの名前 |
| --body-file | ⑤ Markdownレポート |
| --attach | ③④ 画像・動画の添付 |

存在しないファイルの --attach は省略してください。
添付には対象リポジトリへの書き込み権限が必要です。

## ⑤ GitHubで確認する

PRのArtifactsタブを開きます。

### 表示イメージ

```text
PR #123
├── Conversation
├── Commits
├── Checks
├── Files changed
└── Artifacts
    └── e2e-report
        ├── テスト結果一覧
        ├── スクリーンショット
        └── 操作動画
```

## ⑥ 修正後に再投稿する

新しい日付のフォルダを指定して、同じ名前で投稿します。

```bash
DIR="test-results/2026-12-18_150000"

gh pr-artifact publish 123 \
  --name e2e-report \
  --body-file "$DIR/e2e-report.md" \
  --attach "$DIR/video.webm"
```

同じ投稿者・同じ名前であれば、新しいバージョンとして更新されます。

## ⑦ 最終的にはコマンド化する

毎回フォルダを指定するのは面倒なので、独自の投稿スクリプトを作成するのがおすすめです。

```text
frontend/
├── scripts/
│   ├── generate-e2e-report.ts
│   └── publish-e2e-report.ts
├── test-results/
├── playwright.config.ts
└── package.json
```

最終的な操作はこの2つだけにします。

```bash
# E2E実行・レポート生成
npm run e2e

# 実行結果をPRに投稿
npm run e2e:publish -- 123
```

投稿スクリプトには以下を実装します。

- 最新の実行フォルダを取得
- 実行時のコミットSHAとPRのコミットSHAを照合
- Markdownレポートを取得