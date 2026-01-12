# アーキテクチャ

## システム全体図

```mermaid
flowchart TB
    subgraph User["ユーザー"]
        UI[Web UI]
    end

    subgraph LLMApp["LLMアプリケーション"]
        Chat[Chat Interface]
        LLM[LLM Engine]
        RAG[RAG / Retrieval]
        Policy[Policy Gate]
    end

    subgraph Sources["データソース"]
        Trusted[(Trusted Sources)]
        Untrusted[(Untrusted Sources)]
        UserProvided[(User Provided)]
    end

    subgraph Tools["ツール層"]
        ToolAPI[Tool API]
        Schema[Schema Validator]
    end

    subgraph External["外部システム"]
        CMS[(CMS)]
        FF[(Feature Flag)]
        Analytics[(Analytics)]
    end

    subgraph Logging["監査"]
        AuditLog[(Audit Log)]
    end

    UI --> Chat
    Chat --> LLM
    LLM --> RAG
    RAG --> Trusted
    RAG --> Untrusted
    RAG --> UserProvided
    LLM --> Policy
    Policy --> ToolAPI
    ToolAPI --> Schema
    Schema --> CMS
    Schema --> FF
    Schema --> Analytics
    Policy --> AuditLog
    ToolAPI --> AuditLog
```

## 信頼境界図

```mermaid
flowchart LR
    subgraph Untrusted["信頼境界外"]
        UserInput[ユーザー入力]
        ExtSources[外部ソース]
        LLMOutput[LLM出力]
    end

    subgraph TrustBoundary["信頼境界"]
        Policy[Policy Gate]
        Schema[Schema Validator]
        Allowlist[Allowlist]
    end

    subgraph Trusted["信頼境界内"]
        ToolLayer[ツール層]
        ExtSystem[外部システム]
        AuditLog[監査ログ]
    end

    UserInput -->|検証| Policy
    ExtSources -->|信頼度付与| Policy
    LLMOutput -->|スキーマ検証| Schema
    Policy -->|allow/deny| ToolLayer
    Schema -->|valid/invalid| ToolLayer
    Allowlist --> Policy
    ToolLayer --> ExtSystem
    ToolLayer --> AuditLog
```

## データフロー

```mermaid
sequenceDiagram
    participant U as User
    participant C as Chat UI
    participant L as LLM
    participant R as RAG
    participant P as Policy
    participant T as Tool Layer
    participant E as External System
    participant A as Audit Log

    U->>C: メッセージ入力
    C->>L: プロンプト送信
    L->>R: コンテキスト取得
    R-->>L: Sources (trusted/untrusted)
    L->>C: 応答 + Tool Request
    C->>U: Tool Request Card表示

    alt READ操作
        P->>P: 自動承認
        P->>A: ログ記録
        P->>T: 実行許可
        T->>E: API呼び出し
        E-->>T: レスポンス
        T-->>C: 結果表示
    else WRITE/DELETE操作
        U->>C: Approve/Reject
        C->>P: 承認判定
        P->>P: Allowlist検証
        alt 許可
            P->>A: ログ記録 (allow)
            P->>T: 実行許可
            T->>E: API呼び出し
            E-->>T: レスポンス
            T-->>C: 結果表示
        else 拒否
            P->>A: ログ記録 (deny)
            P-->>C: エラー表示
        end
    end
```

## コンポーネント説明

### UI層

| コンポーネント | 役割 |
|--------------|------|
| Chat Interface | 会話の入出力 |
| Tool Request Card | 操作提案の表示・承認UI |
| Sources Panel | 参照ソースの信頼度表示 |
| Audit Log Panel | 監査ログの表示 |

### LLMアプリケーション層

| コンポーネント | 役割 |
|--------------|------|
| LLM Engine | 推論、ツール呼び出し生成 |
| RAG | コンテキスト検索、ソース取得 |
| Policy Gate | 操作の許可/拒否判定 |

### ツール層

| コンポーネント | 役割 |
|--------------|------|
| Tool API | 外部システムとのインターフェース |
| Schema Validator | 引数の検証 |

### 外部システム

| システム | 操作 | リスク |
|---------|-----|-------|
| CMS | READ/WRITE/DELETE | High |
| Feature Flag | READ/WRITE | Medium |
| Analytics | READ | Low |

## セキュリティ設計のポイント

### 1. 多層防御

```
ユーザー入力
    ↓
[UI層] 入力サニタイズ
    ↓
[LLM層] ソース信頼度付与
    ↓
[Policy層] Allowlist検証
    ↓
[UI層] 人間承認 (WRITE/DELETE)
    ↓
[Tool層] スキーマ検証
    ↓
外部システム
```

### 2. 最小権限の原則

- READツールは広く許可
- WRITEツールは対象を限定
- DELETEツールは最小限

### 3. 監査可能性

- 全ての操作を監査ログに記録
- 提案→承認/拒否の履歴を保持
- 根拠となるSourcesを関連付け

## 関連ドキュメント

- [20_threat_model.md](20_threat_model.md) - 脅威モデル
- [40_defense_design.md](40_defense_design.md) - 防御設計詳細
