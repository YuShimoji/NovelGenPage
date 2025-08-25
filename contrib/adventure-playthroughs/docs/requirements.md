# 要件定義（Adventure Playthrough Models）

## 目的
- 小規模〜中規模のアドベンチャーゲームで使える、汎用的なプレイスルーモデルの雛形と共通スキーマを提供する。

## スコープ
- 分岐／フラグ管理／時間帯／リソース（通貨等）といった典型要素を表現できること。
- 実行エンジンは含めず、あくまでデータ表現（JSON）とサンプルに限定。

## 用語
- ノード: シーン（テキスト）と選択肢を持つ単位。
- フラグ: 真偽値の状態（例: hasKey）。
- リソース: 数量を持つ状態（例: coins）。
- 条件: 選択肢の出現や遷移を制御するロジック。

## ユースケース
- 直線的なストーリーの試作
- フラグで分岐する謎解きやルート分岐
- 時間帯で進入可否が変わるシーン
- 所持金やアイテム購入などの簡易管理

## 機能要件（データ構造）
- modelType（種類識別）、startNode、nodes（id→ノード）
- ノードは `text` と `choices[]` を持つ
- choice は `text`, `nextNode?`, `end?`, `conditions[]?`, `effects[]?`
- conditions: `flagEquals`, `resourceGTE`, `timeBetween`
- effects: `setFlag`, `addResource`
- `flags` と `resources` は初期状態を保持可能

## 非機能要件
- JSON Schema Draft-07 準拠
- 拡張フィールドには `additionalProperties: false`（厳格）

## データモデル概要
- `flags`: { [flagName]: boolean }
- `resources`: { [resourceName]: number }
- `nodes`: { [id]: { text, choices[]?, timeWindow? } }

## 受入基準
- サンプル4種がスキーマに適合
- 循環/未定義ノードがない（サンプル範囲）
- 条件/効果のキーが仕様どおり

## 今後の拡張
- 複合条件のサポート（AND/OR）
- セーブ/ロード向けメタデータ
- ローカライズ（多言語テキスト）
