```mermaid
flowchart TD
    START([開始]) --> Q1

    Q1["**Q1: このエージェントを構築するのは誰?**"]
    Q1 -->|ビジネス ユーザー / ノーコード| Q1A["AB:3 · CS:1 · Foundry:0"]
    Q1 -->|ローコード メーカー / IT プロ| Q1B["AB:1 · CS:3 · Foundry:0"]
    Q1 -->|"🔀 プロの開発者"| Q1C["AB:0 · CS:2 · Foundry:3\n→ タイブレーカー: AB 同点 → CS 優先"]
    Q1 -->|"🔀 データ サイエンティスト / AI-ML"| Q1D["AB:0 · CS:0 · Foundry:3\n→ ペルソナ選好: CS を常に AB より上\n→ タイブレーカー: CS/Foundry 同点 → CS 優先"]

    Q1A & Q1B & Q1C & Q1D --> Q8

    Q8["**Q8: このエージェントを利用するのは誰?**"]
    Q8 -->|社内の従業員のみ| Q8A["AB:3 · CS:3 · Foundry:1"]
    Q8 -->|"⚠️ 外部ユーザー"| Q8B["AB:0 · CS:3 · Foundry:3\n→ ハード ルール: AB=0"]
    Q8 -->|未決定| Q8D["AB:2 · CS:2 · Foundry:1"]

    Q8A & Q8B & Q8D --> Q2

    Q2["**Q2: ユーザーはどこで利用?**"]
    Q2 -->|Microsoft 365 アプリ内| Q2A["AB:3 · CS:3 · Foundry:1"]
    Q2 -->|"⚠️ カスタム アプリ / Web サイト"| Q2B["AB:0 · CS:3 · Foundry:2\n→ ハード ルール: AB=0"]
    Q2 -->|"⚠️ バックグラウンド / イベント起動"| Q2C["AB:0 · CS:2 · Foundry:3\n→ ハード ルール: AB=0"]
    Q2 -->|複数の場所 / 未決定| Q2D["AB:1 · CS:3 · Foundry:2"]

    Q2A & Q2B & Q2C & Q2D --> Q4

    Q4["**Q4: このエージェントに何をさせる?**"]
    Q4 -->|Q&A、情報検索、要約| Q4A["AB:3 · CS:3 · Foundry:1"]
    Q4 -->|マルチターン会話| Q4B["AB:2 · CS:3 · Foundry:2"]
    Q4 -->|"⚠️ 複数ステップのタスク / アクション実行"| Q4C["AB:0 · CS:3 · Foundry:3\n→ ハード ルール: AB=0"]
    Q4 -->|"⚠️ 複雑なワークフロー / マルチ エージェント"| Q4D["AB:0 · CS:1 · Foundry:3\n→ ハード ルール: AB=0"]

    Q4A & Q4B & Q4C & Q4D --> Q3

    Q3["**Q3: エージェントが必要とする情報は?**"]
    Q3 -->|Microsoft 365 のコンテンツ| Q3A["AB:3 · CS:2 · Foundry:0"]
    Q3 -->|"その他の業務システム"| Q3B["AB:1 · CS:3 · Foundry:2"]
    Q3 -->|"⚠️ 高度な / 専用のデータ ソース"| Q3C["AB:0 · CS:1 · Foundry:3\n→ ハード ルール: AB=0"]
    Q3 -->|M365 + 他システムの混在| Q3D["AB:1 · CS:3 · Foundry:2"]

    Q3A & Q3B & Q3C & Q3D --> SCORE

    SCORE["**ハード ルールの適用 + スコア合計**\n合計前: ハード ルールにより該当プラットフォームをゼロに\nプラットフォームごとの最大値: 15 ポイント"]

    SCORE --> PREF["**ペルソナ選好**\nソフト オーバーライド: スコアを変えずに\n順位だけを強制する\n(例: q1d → CS を常に AB より上)"]

    PREF --> RESULT["**おすすめのしきい値**\n12–15: 非常に適している\n8–11: よく適合\n4–7: 部分的に適合\n0–3: 推奨されません"]

    RESULT --> NOTES["**後処理**\n質問間の矛盾注記\n勝者ペルソナ ミスマッチ警告\n同点処理 → 補完的なペア"]

    style Q1C fill:#e8f0fe,stroke:#4a86e8
    style Q1D fill:#e8f0fe,stroke:#4a86e8
    style Q8B fill:#fff3cd,stroke:#ffc107
    style Q2B fill:#fff3cd,stroke:#ffc107
    style Q2C fill:#fff3cd,stroke:#ffc107
    style Q4C fill:#fff3cd,stroke:#ffc107
    style Q4D fill:#fff3cd,stroke:#ffc107
    style Q3C fill:#fff3cd,stroke:#ffc107
    style SCORE fill:#e8f4fd,stroke:#0078D4
    style PREF fill:#e8f0fe,stroke:#4a86e8
    style RESULT fill:#d4edda,stroke:#28a745
    style NOTES fill:#f8f0fb,stroke:#6f42c1
```
