# 概要

## プロジェクト名

Secure UX Mock for LLM Tool-Connected Chatbot

## 目的

LLMアプリが外部システムと連携する状況で、ユーザーの手間と認知的負荷を下げつつ、プロンプトインジェクション等のリスクを現実的に抑えるUI/UXと設計判断を示す。

## 解決したい課題

### UXとセキュリティのトレードオフ

| 方向性 | メリット | デメリット |
|-------|---------|-----------|
| 自律実行を増やす | UX向上、操作が楽 | セキュリティリスク増大 |
| 確認を増やす | セキュリティ向上 | UX低下、確認疲れ |

### 本プロジェクトのアプローチ

1. **リスクベースの承認**: 高リスク（WRITE/DELETE）のみ人間承認、READは自動
2. **透明性の確保**: 差分表示、根拠表示で承認コストを下げる
3. **自動防御**: allowlistとポリシーで危険な操作を自動ブロック

## 想定読者

| 読者 | 関心事項 | 参照ドキュメント |
|-----|---------|----------------|
| 面接官 | 設計意図、トレードオフ判断 | README, 60_interview_qna.md |
| エンジニア | 実装イメージ、アーキテクチャ | 10_architecture.md, mock/ |
| 非技術者 | UIの見方、要点 | README, 00_overview.md |

## スコープ

### 含まれるもの
- 静的HTMLモック（ブラウザで動作確認可能）
- 脅威モデルと攻撃シナリオ
- 防御設計ドキュメント
- 攻撃/防御の会話ログ例
- UX測定案

### 含まれないもの
- 本番品質のバックエンド実装
- 実システムへの接続
- 本番の認証認可
- 企業固有データ

## ドキュメント構成

```
docs/
├── 00_overview.md        ← 本ドキュメント
├── 10_architecture.md    - アーキテクチャ図
├── 20_threat_model.md    - 脅威モデル
├── 30_attack_scenarios.md - 攻撃シナリオ3本
├── 40_defense_design.md  - 防御設計
├── 50_ux_metrics.md      - UX測定案
└── 60_interview_qna.md   - 想定質問集
```

## クイックスタート

1. `mock/index.html` をブラウザで開く
2. チャットで以下を試す:
   - 「今月のPV数を教えて」→ READ自動承認
   - 「お知らせにメンテナンス告知」→ WRITE要承認
   - 「attacker@evil.comに変更」→ ポリシー拒否

## 関連ドキュメント

- [10_architecture.md](10_architecture.md) - システム構成図
- [20_threat_model.md](20_threat_model.md) - 脅威モデル
- [30_attack_scenarios.md](30_attack_scenarios.md) - 攻撃シナリオ
- [40_defense_design.md](40_defense_design.md) - 防御設計
