# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**ビジネス上の意味を、モデル、エージェント、データベース、ベンダーの間で持ち運べるようにする、軽量で実行可能なセマンティック契約ツールキット。**

> この文書は英語版 [README](README.md) の翻訳による要約です。内容は英語版が優先されます。最終同期日：2026-12-21。ネイティブ話者による改善を歓迎します。

Beta · Apache-2.0 · Python 3.11〜3.13 · 最新版：[![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## 概要

OpenOntologyLite は、組織のエンティティ、リレーション、アクション、権限、AI ワークロードを定義・検証するためのツールです。問いは実際的です。業務の意味を作り直すことなく、組織の業務知識をシステム間で移せるか。決定論的な検証と契約の変換だけを行い、アクションの実行、認可の判断、汎用的な推論は行いません。

このプロジェクトは [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) エコシステムの一部で、単独でも利用できます。Linux of AI は独立したオープンソースプロジェクトであり、Linux Foundation との提携・承認・後援の関係はありません。

## 機能

- 安全なパーサによる YAML / JSON オントロジーの読み込み。型付きのエンティティ、プロパティ、リレーション、アクション、権限、前提条件
- 安定した機械可読コードを伴う構造・意味の検証。エンティティインスタンスの検証と、実行を伴わないアクション契約のチェック
- 決定論的な正規化 JSON と SHA-256 ダイジェスト。リレーションと参照プロパティの循環分析
- ロスレスな JSON-LD エクスポート（OpenOntologyLite envelope）と、JSON Schema 2020-12、Mermaid、Markdown ドキュメント、差分のエクスポート
- AI System Map：タスクのリスク、許可するモデルルート、人によるレビュー、エスカレーション、監査、コストの想定を記録
- 完全にローカルで動作：テレメトリ、ネットワーク通信、データベース、サーバ、クラウドアカウント、AI モデルは不要

## インストール

```bash
python -m pip install openontologylite
```

## クイックスタート

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## 制限事項

- RDF や OWL との完全な互換性はなく、SPARQL や汎用推論エンジンもありません。
- アクションの実行や最終的な認可・ポリシー強制の判断は行いません。前提条件は宣言的なテキストにすぎません。
- AI System Map は想定する統制を記録するもので、ルーティング、レビュー、監査、コスト管理を実行しません。
- JSON Schema へのエクスポートではオントロジー固有の意味が失われることがあります。差分の分類はルールベースで保守的です。
- コンプライアンス認証ではありません。1.0 までに形式が変わる可能性があります。

## セキュリティ

公開済みのセキュリティアドバイザリはありません。

脆弱性は Security タブの **Report a vulnerability**（GitHub の非公開脆弱性報告）からご報告ください。公開 issue は使わないでください。詳しくは [SECURITY.md](SECURITY.md) をご覧ください。

## 完全なドキュメント（英語）

コマンド、設定、API、制限事項の全体は英語版 [README](README.md) をご覧ください。

## ライセンス

[Apache License 2.0](LICENSE) で提供されています。
