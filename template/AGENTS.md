# エージェント行動指針

画面のある新規開発・仕様変更では、まず [対象全体の静的 HTML](docs/standards/mock-driven-development.md#preview) を作成・更新し、導線が固まってからユースケース・シナリオ、設計・実装へ進みます。初期記入欄や例示は確定仕様や検証実績ではありません。

作業時は下表の正本を参照します。

| 作業 | 参照する正本 |
| --- | --- |
| すべての変更 | [プロジェクト定義](docs/project.md)、[仕様変更の対象](docs/document-policy.md#agreements)、[変更手続き](docs/standards/design-and-documentation.md#agreement-changes) |
| 画面案・仕様・設計・実装・テストの作成・変更・レビュー | [設計・実装の原則](docs/standards/design-and-documentation.md#implementation-principles)、既存の画面案、作成済みの対象ユースケース・シナリオと受け入れ条件 |
| 全体構造・共通方針・設計上の制約の参照と変更 | [アーキテクチャ](docs/architecture.md)、[全体設計と先行してよい成果物](docs/standards/design-and-documentation.md#architecture-method) |
| 対象機能の設計・実装・レビュー | 対象ユースケースから参照する `docs/design/UCP-n.md`。必要な設計だけを読む |
| データ操作・保存設計の参照と変更 | `docs/design/data.dbml` の関連する定義・制約、`docs/design/data.md` の型の対応、対象の実現パターン |
| 層・抽象化・依存関係などの追加 | [仕組みの追加基準](docs/standards/design-and-documentation.md#design-decisions) |
| 系列の追加・変更、次の系列やユースケースへ進む判断 | [適用範囲](docs/document-policy.md#mock-scope)、[モック駆動開発の標準](docs/standards/mock-driven-development.md#workflow)、[ユースケース一覧](docs/project.md#usecases) から参照する本文と受け入れ条件 |
| 文書の作成・変更・移動・削除 | [文書と記録の基準](docs/standards/design-and-documentation.md#document-roles) |
| 画面案・ユースケース・シナリオ文書の作成・変更・改名 | [文書作成用スキル](.agents/skills/usecase-docs/SKILL.md)と同梱雛形 |
| 導入、規約・標準・文書方針の改訂 | [文書方針](docs/document-policy.md)、[標準の扱い](docs/standards/design-and-documentation.md) |

## 作業原則

- **着手・再開**: 依頼と既存資料から対象範囲を特定し、[作業手順](docs/standards/mock-driven-development.md#workflow) の未完了の箇所から再開します。画面案は対象全体、仕様の具体化・実装・検証は1系列ずつです。
- **確認の判断**: [確認条件](docs/standards/mock-driven-development.md#decisions) に該当する場合だけ利用者に尋ねます。通常の作業は自律的に進め、回答待ちでも同じ範囲でその判断に依存しない作業は続けます。明示された停止点や許可の範囲を越えません。
- **テストコード**: [テスト標準](docs/standards/testing.md) に従います。
- **スコープの遵守**: 依頼範囲に必要な作業のみを進め、推測による機能追加や無関係なリファクタリングは行いません。調査・評価の依頼では所見を成果物とし、実装は変更しません。
- **文書管理**: 配布元管理の資材は採用先で改変せず、[文書方針第1節](docs/document-policy.md#adoption) に従って一組で更新します。文書の更新・整理は [文書と記録の基準](docs/standards/design-and-documentation.md#document-roles) に従います。規約・標準・文書方針の改訂は実装作業から分離します。
- **完了基準と報告**: 完了前に必要なテストと `scripts/doc_check.py` を実行して会話で出力を報告し、[完了基準](docs/standards/design-and-documentation.md#completion) に照らして確認します。未実施の検証は「未検証」と明記し、必要な検証が残る作業を完了扱いにしません。失敗は原因と影響範囲、再開に必要な事項を報告します。
