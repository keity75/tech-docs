# tech-docs

業務ドメイン（勤怠管理・決済・予約など）の仕様や技術要素を調査し、その結果をまとめるためのドキュメントリポジトリ。

## 執筆ルール
- 新規ドキュメントは `_templates/` のテンプレートをコピーして作成する
- 事実と推測を区別して書く。推測・未確認事項は「未解決事項」に明記する
- 外部サービスの設計調査では、情報の確度タグ（`[公式]` `[観測]` `[推測]`）を付ける
- 外部情報は出典URLと取得日を必ず残す（仕様は変わるため）
- 図は `assets/diagrams/` に置き、相対パスで参照する（Mermaid が使える場合は本文内に記述してよい）
- ファイル名は kebab-case、言語は日本語
- 各ドメインのディレクトリには `README.md`（概要・目次）を置く

## ディレクトリ構成
| パス | 内容 |
|------|------|
| `_templates/` | 調査ドキュメントのテンプレート |
| `domains/` | 業務ドメイン別の仕様調査 |
| `systems/` | 既存アプリ・サービスの設計調査（Excel, Slack, LINE など） |
| `technologies/` | 技術解説（HTTPS, SSH, Docker など） |
| `cross-cutting/` | ドメイン横断の技術・共通仕様 |
| `assets/` | 画像・図表 |

## 目次

### ドメイン
- [勤怠管理](domains/attendance/README.md)
- [決済](domains/payment/README.md)
- [予約システム](domains/reservation/README.md)

### システム設計調査
- [一覧](systems/README.md): [Excel](systems/excel/README.md) / [Slack](systems/slack/README.md) / [LINE](systems/line/README.md)

### 技術解説
- [一覧](technologies/README.md): [HTTPS](technologies/network/https.md) / [SSH](technologies/network/ssh.md) / [Docker](technologies/container/docker.md)

### 横断テーマ
- [認証・認可](cross-cutting/authentication.md)
- [監査ログ](cross-cutting/audit-log.md)
- [通知](cross-cutting/notification.md)

### テンプレート
- [技術解説](_templates/tech-explainer-template.md)（「〇〇とは」「どう動くか」の解説）
- [システム設計調査](_templates/system-design-template.md)（処理フロー・DB・API など既存サービスの設計調査）
- [ドメイン仕様調査](_templates/domain-spec-template.md)
