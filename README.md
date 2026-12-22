# AWS Technical Research

AWS公式情報をベースに作成した、バックアップ設計・セキュリティ・費用試算・実環境検証向けの公開ナレッジ

## Amazon Redshift × AWS Backup

調査基準日：2026-09-10

**[Redshift × AWS Backup 公開ナレッジを開く](redshift/README.md)**

報告書、費用試算、AWS公式根拠、AWS CLI根拠をすべてMarkdown化し、GitHubのブラウザ画面だけで閲覧できる構成

### 公開方針

- DOCX/XLSXのダウンロードを前提にしない
- 文書はMarkdown、スプレッドシートはMarkdownテーブルとして公開
- 費用試算テーブルは作成時点の値を固定した閲覧用スナップショット
- AWSアカウント固有情報、認証情報、秘密鍵、パスワード、実環境の内部情報は公開しない

## AWS コスト算出ナレッジ

調査基準日：2026-10-06

公式ドキュメントの記載に基づき、Redshift と DynamoDB を 1 リソースとして扱ったときのコスト算出手順と、AWS Backup でバックアップを管理する場合の費用の出し方を公開。経営層向け説明と技術詳細を対にしている。

- [Redshift 経営層向け説明](cost/redshift/executive/index.html)
- [Redshift 技術詳細](cost/redshift/index.html)
- [DynamoDB 経営層向け説明](cost/dynamodb/executive/index.html)
- [DynamoDB 技術詳細](cost/dynamodb/index.html)
- [AWS Backup 経営層向け説明](cost/aws-backup/executive/index.html)
- [AWS Backup 技術詳細](cost/aws-backup/index.html)

### 注意

本成果物はAWS公式公開情報を根拠とした調査・設計検討用資料。実環境でのBackup取得、Restore、攻撃模擬試験、料金測定の完了や、本番採用の承認を意味しない

## サイバー攻撃トレンド／XaaS セキュリティ

調査基準日：2026-11-20

- [サイバー攻撃トレンドの変遷と2027〜2028年の脅威予測](security/cyberattack-trends-xaas-2026-11-20.md) — 2020〜2026年の歴史、SaaS攻撃、IDaaS・iPaaS・CI/CD・AIaaS・バックアップ管理面への波及、推奨対策、一次資料18件

## AWS Backup クロスアカウント二次バックアップ事前調査

- [プロンプト（全文コピー対応ページ）](aws-backup-copy-survey/index.html)
- [Markdown原文](aws-backup-copy-survey/prompt.md)
