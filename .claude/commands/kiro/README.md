# Kiro Spec-Driven Development Commands

cc-sdd（Spec-Driven Development）ツールによって追加された、仕様駆動開発のためのスラッシュコマンドです。

## 🚀 基本ワークフロー

### 新規プロジェクト
```
/kiro:spec-init <機能の説明>        # 仕様を初期化
/kiro:spec-requirements <ID>       # 要件書を作成
/kiro:spec-design <ID> -y          # 設計書を作成
/kiro:spec-tasks <ID> -y           # タスクリストを作成
/kiro:spec-impl <ID> <タスクID>    # 実装を開始
```

### 既存プロジェクト（推奨）
```
/kiro:steering                      # プロジェクト文脈を学習
/kiro:spec-init <機能の説明>        # 仕様を初期化
/kiro:validate-gap <ID>            # 既存コードとの差分分析（オプション）
/kiro:spec-design <ID> -y          # 設計書を作成
```

## 📝 利用可能なコマンド

### コア開発ワークフロー

- **`/kiro:steering`** - プロジェクトのコンテキスト（技術スタック、構造、慣例）を学習・更新
- **`/kiro:spec-init <説明>`** - 新しい機能仕様を初期化（`.kiro/specs/[feature]/`を作成）
- **`/kiro:spec-requirements <ID>`** - 詳細な要件書を生成
- **`/kiro:spec-design <ID>`** - アーキテクチャと技術設計書を生成
- **`/kiro:spec-tasks <ID>`** - 実装タスクリストを生成
- **`/kiro:spec-impl <ID> <タスクID>`** - 特定のタスクを実装

### 検証・カスタマイズ

- **`/kiro:validate-design <ID>`** - 設計の妥当性を検証
- **`/kiro:validate-gap <ID>`** - 既存コードベースとの差分を分析
- **`/kiro:spec-status`** - すべての仕様のステータスを表示
- **`/kiro:steering-custom`** - カスタムステアリングドキュメントを作成

## 📂 ディレクトリ構造

```
.kiro/
├── steering/           # プロジェクトメモリ（AI学習用）
│   ├── product.md     # 製品概要
│   ├── tech.md        # 技術スタック
│   └── structure.md   # プロジェクト構造
└── specs/             # 機能仕様
    └── [feature-name]/
        ├── spec.json        # メタデータ・承認状態
        ├── requirements.md  # 要件書
        ├── design.md       # 設計書
        └── tasks.md        # タスクリスト
```

## 🎯 使用例

### 1. 最初にプロジェクト学習
```
/kiro:steering
```
→ `.kiro/steering/` にプロジェクトの文脈が保存される

### 2. 新機能の仕様を作成
```
/kiro:spec-init ユーザー認証機能の実装
```
→ `.kiro/specs/user-authentication/` が作成される

### 3. 要件書を生成
```
/kiro:spec-requirements user-authentication
```
→ `requirements.md` が作成される

### 4. 設計書を生成
```
/kiro:spec-design user-authentication -y
```
→ `design.md` が作成される（`-y`で自動承認）

### 5. タスクリストを生成
```
/kiro:spec-tasks user-authentication -y
```
→ `tasks.md` が作成される

### 6. タスクを実装
```
/kiro:spec-impl user-authentication task-001
```
→ タスクの実装を開始

## ✨ 特徴

- ✅ **AI-DLC統合** - 要件→設計→タスク→実装の構造化ワークフロー
- ✅ **プロジェクトメモリ** - AIがコードベース、パターン、慣例を学習
- ✅ **承認フロー** - 各フェーズで承認を管理
- ✅ **差分分析** - 既存コードとの整合性を検証
- ✅ **日本語対応** - すべてのドキュメントが日本語で生成される

## 📚 詳細情報

詳細なドキュメントは各コマンドファイルを参照してください：
- [spec-init.md](./spec-init.md) - 仕様初期化の詳細
- [steering.md](./steering.md) - ステアリング管理の詳細
- その他のコマンドファイル

## 🔗 関連リンク

- [cc-sdd GitHub Repository](https://github.com/gotalab/cc-sdd)
- [Kiro Spec-Driven Development](https://kiro.co/)
