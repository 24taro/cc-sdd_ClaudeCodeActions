# GitHub Actions トラブルシューティングガイド

このドキュメントは、Kiro Spec ワークフローで発生する一般的な問題の診断と解決方法を提供します。

## 目次
- [ワークフローが "Setting up Claude Code" で止まる](#ワークフローが-setting-up-claude-code-で止まる)
- [jq parse error / Invalid numeric literal](#jq-parse-error--invalid-numeric-literal)
- [認証エラー (401 Unauthorized)](#認証エラー-401-unauthorized)
- [タイムアウトエラー](#タイムアウトエラー)
- [権限エラー](#権限エラー)

---

## ワークフローが "Setting up Claude Code" で止まる

### 症状
```
Installing Claude Code...
Setting up Claude Code...
```
で進行が止まり、最終的にタイムアウトする。

### 原因
以下のいずれかが考えられます：

1. **`id-token: write` 権限の欠如**
   - Claude Code Action は OIDC 認証を使用するため、この権限が必須
   - エラーメッセージ: `Unable to get ACTIONS_ID_TOKEN_REQUEST_URL env variable`

2. **Bun インストールのインテグリティエラー**
   - GitHub Actions/Docker環境で `bun install` が非決定的に失敗する既知の問題
   - エラーメッセージ: `error: Integrity check failed for tarball`

3. **OAuth トークンの問題**
   - トークンの有効期限切れ
   - トークンのスコープ不足
   - トークンが正しく設定されていない

### 解決策

#### ステップ1: 権限を確認
すべてのワークフローファイルに以下が含まれているか確認：

```yaml
permissions:
  contents: write
  issues: write
  pull-requests: write
  id-token: write  # ✅ これが必須
```

#### ステップ2: ワークフローを再実行
Bun のインテグリティエラーは非決定的なため、単純な再実行で成功する可能性があります。

GitHub Actions UI で「Re-run all jobs」をクリックしてください。

#### ステップ3: OAuth トークンを確認
リポジトリの Settings → Secrets and variables → Actions で以下を確認：

- `CLAUDE_CODE_OAUTH_TOKEN` が設定されているか
- トークンの有効期限が切れていないか

**トークンの再生成**:
```bash
# ローカル環境で実行
claude setup-token
# 出力されたトークンを GitHub Secrets に追加
```

#### ステップ4: API Key 認証への切り替え（推奨）
OAuth 認証が不安定な場合、API Key 認証に切り替えることを推奨：

1. [Anthropic Console](https://console.anthropic.com/) から API Key を取得
2. GitHub Secrets に `ANTHROPIC_API_KEY` として追加
3. ワークフローファイルを以下のように変更：

```yaml
- name: Run Claude Code
  uses: anthropics/claude-code-action@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    # claude_code_oauth_token は削除
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}  # ✅ 追加
```

---

## jq parse error / Invalid numeric literal

### 症状
```
Warning: Failed to process output for execution metrics
jq: parse error: Invalid numeric literal at line 1, column 12
cat: /home/runner/work/_temp/claude-execution-output.json: No such file or directory
Error: Process completed with exit code 1
```

Claude Code のインストールは成功するが、実行結果の処理で失敗する。

**ログに `permission_denials` が含まれている場合**:
```json
"permission_denials": [
  {
    "tool_name": "Bash",
    "tool_input": {
      "command": "git checkout -b feature/..."
    }
  }
]
```

### 原因

#### 原因1: Permission Denials（権限拒否）- **最も一般的**
Claude Code が git 操作（checkout, commit, push など）を実行しようとしましたが、hooks により権限が拒否されました。

CI/CD 環境では、対話的な権限確認ができないため、デフォルトで拒否されます。

#### 原因2: Stream JSON の既知の問題
**既知の問題** (Issue #1920): `--output-format stream-json` が間欠的に最終結果イベント `{"type":"result",...}` を送信しないため、出力が不完全になります。

これにより：
1. プロセスが正常に終了しない
2. 出力ファイルが不完全なJSONになる
3. jq が JSON を解析できない

この問題は **非決定的** に発生し、同じワークフローでも成功したり失敗したりします。

### 解決策

#### ステップ1: Permission Denials の確認
ログに `"permission_denials"` が含まれているか確認：

```bash
# GitHub Actions ログで検索
grep -i "permission_denials" <log-file>
```

**permission_denials がある場合**:
→ `--dangerously-skip-permissions` フラグを追加（✅ 推奨解決策）

```yaml
claude_args: "--max-turns 20 --dangerously-skip-permissions"
```

このフラグにより、Claude Code は CI/CD 環境で権限確認をスキップし、自動的に操作を実行します。

**セキュリティ注意事項**:
- GitHub Actions 環境は隔離されているため、このフラグは安全です
- ローカル開発環境では使用しないでください

#### ステップ2: デバッグ出力を確認
`show_full_output: true` が設定されている場合、完全なログを確認して実際に何が実行されたかを確認してください。

Claude Code は正常に動作している可能性があり、単に出力の後処理に失敗しているだけかもしれません。

#### ステップ3: ワークフローを再実行（permission_denials がない場合のみ）
この問題は非決定的なため、再実行で成功する可能性が高いです：

1. GitHub Actions UI で「Re-run all jobs」をクリック
2. 2-3回再試行してください

#### ステップ4: issue を報告
この問題が継続的に発生する場合：

1. [claude-code-action リポジトリ](https://github.com/anthropics/claude-code-action/issues)に issue を報告
2. 以下の情報を含めてください：
   - ワークフローログ全文
   - 使用している claude-code-action のバージョン
   - 再現率（10回中何回失敗するか）

#### ステップ5: 回避策（暫定）
完全なログを確認して、Claude Code が実際にタスクを完了している場合、以下の対応を検討：

1. **continue-on-error を true に変更**（非推奨）:
   ```yaml
   - name: Run Claude Code
     continue-on-error: true  # 出力処理エラーを無視
   ```

2. **手動でファイルを確認**:
   ワークフローが失敗しても、ファイルが正しく生成されている可能性があるため、リポジトリを確認してください。

### 長期的な解決策
この問題は claude-code-action の上流（Claude Code CLI）で修正される必要があります。
- 追跡issue: https://github.com/anthropics/claude-code/issues/1920
- 修正されるまで、非決定的なエラーとして扱う必要があります

---

## 認証エラー (401 Unauthorized)

### 症状
```
Error: 401 Unauthorized
Authentication failed
```

### 原因
- API Key または OAuth トークンが無効
- トークンの有効期限切れ
- 権限スコープの不足

### 解決策

1. **API Key の確認**:
   - [Anthropic Console](https://console.anthropic.com/) でAPI Keyが有効か確認
   - 必要に応じて新しいキーを生成

2. **OAuth トークンの再生成**:
   ```bash
   claude setup-token
   ```

3. **シークレット名の確認**:
   - `ANTHROPIC_API_KEY` または `CLAUDE_CODE_OAUTH_TOKEN`
   - タイポがないか確認

---

## タイムアウトエラー

### 症状
```
Error: The operation was canceled.
```
ワークフローが設定時間内に完了せず、キャンセルされる。

### 原因
- Claude Code のタスクが予想以上に時間がかかっている
- ネットワーク遅延
- claude-code-action の内部問題

### 解決策

1. **タイムアウト時間の調整**:
   現在の設定を確認：
   - spec-init: 30分
   - spec-requirements: 35分
   - spec-requirements-review: 50分
   - spec-design: 40分
   - spec-design-review: 60分
   - spec-tasks: 35分
   - spec-tasks-review: 55分

   必要に応じて増加させる：
   ```yaml
   jobs:
     spec-init:
       timeout-minutes: 45  # 30分 → 45分に増加
   ```

2. **デバッグログの有効化**:
   ```yaml
   env:
     ANTHROPIC_LOG: debug
   ```

3. **タスクの分割**:
   大きなタスクを小さく分割して実行する。

---

## 権限エラー

### 症状
```
Error: Resource not accessible by integration
Permission denied
```

### 原因
- GitHub App または GITHUB_TOKEN の権限不足
- リポジトリ設定で権限が制限されている

### 解決策

1. **ワークフロー権限の確認**:
   ```yaml
   permissions:
     contents: write      # ✅ ファイル変更に必要
     issues: write        # ✅ Issue コメントに必要
     pull-requests: write # ✅ PR 作成に必要
     id-token: write      # ✅ OIDC 認証に必要
   ```

2. **リポジトリ設定の確認**:
   Settings → Actions → General → Workflow permissions で：
   - "Read and write permissions" を選択
   - "Allow GitHub Actions to create and approve pull requests" をチェック

3. **GitHub App の権限確認** (カスタムAppを使用している場合):
   - Contents: Read & Write
   - Issues: Read & Write
   - Pull requests: Read & Write

---

## デバッグ方法

### ワークフローログの確認
GitHub Actions → 失敗したワークフロー → 各ステップの詳細ログを確認

### デバッグモードの有効化
```yaml
env:
  ANTHROPIC_LOG: debug
  ACTIONS_RUNNER_DEBUG: true  # GitHub Actions のデバッグログ
```

### ローカルでのテスト
```bash
# ローカルで Claude Code を実行して問題を再現
cd /path/to/repo
/kiro:spec-init <feature-description>
```

---

## サポートとリソース

- [Claude Code 公式ドキュメント](https://docs.claude.com/en/docs/claude-code)
- [claude-code-action GitHub Issues](https://github.com/anthropics/claude-code-action/issues)
- [Claude Code トラブルシューティング](https://docs.claude.com/en/docs/claude-code/troubleshooting)

---

**最終更新**: 2025-11-05
