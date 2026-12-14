# テンプレートの保守

本書は配布元における保守指針です。`template/` 内の初期値や記入欄は配布用であり、本リポジトリ自身の作業状況ではありません。

保守時は技術中立性を維持し、過度な規則や記録負担を避け、モックから実処理への移行影響に配慮します。新規の規則は採用プロジェクトで実際に観測された失敗への対応に限定し、根拠のない規則は追加しません。導入手順を変更した場合はルートの [README.md](README.md) も更新します。

## 共通テンプレートと拡張差分の管理

`template/` を技術中立な共通正本、`wails-template/`・`react-template/`・`react-dotnet-template/`・`wpf-template/` を各技術固有の差分とします。初期状態はルートの `mise run init:wails <出力先> --name <製品名>`、`mise run init:react <出力先>`、`mise run init:react-dotnet <出力先> --name <製品名>` または `mise run init:wpf <出力先> --name <製品名>` で、`template/`、選択した拡張ディレクトリ、ルートの `LICENSE` の順に配置し、拡張の `reference/` にあるアプリ一式を製品ルートへコピーします。同名ファイルは拡張側で全体を上書きし、部分マージは行いません。Wails の製品側のみ、`build/app.json` のアプリ ID・表示名・実行ファイル名、Go モジュール名 `wailstemplate`、npm パッケージ名を指定した製品名に合わせます。React・.NET の製品側のみ、参照実装の C# 名前空間 `NotesSample` とソリューション・プロジェクト・アセンブリ名、npm パッケージ名を指定した製品名に合わせます。WPF の製品側のみ、参照実装の C# 名前空間 `WpfNotesSample` とソリューション・プロジェクト・アセンブリ名を指定した製品名に合わせ、保存領域と多重起動判定を参照アプリと分離します（新規ディレクトリへの出力のみを対象とします）。

採用先の新規プロジェクトは、対象技術の `init:*` を必ず配布元ルートから新しい空のディレクトリへ実行して作成します。既存リポジトリへ導入する場合も、まず空の一時ディレクトリへ同じコマンドを実行し、生成結果を確認してから、生成された製品ルートの必要な全構成を既存の製品ルートへ移します。`reference/` だけをコピーして製品コードを新規実装する手順は採用しません。生成後は、製品側の名前置換済みソリューション・プロジェクト・設定・テスト、`reference/` の元の名前と内容、共通資材と `LICENSE`、生成物の除外を確認し、製品側で `python scripts/doc_check.py .` と対象技術に定めた検証コマンドを実行します。

| 対象 | 管理ルール |
| --- | --- |
| `AGENTS.md`、`docs/standards/`、`scripts/doc_check.py`、`.agents/skills/usecase-docs/` | `template/` だけで管理し、拡張側に上書き用ファイルを置かない。採用先では同じ固定コミットから一組で更新する。技術固有の注意は既存の固有文書に記載する。 |
| `LICENSE` | ルートだけで管理し、生成時に配置する。 |
| `README.md`、`docs/project.md`、`docs/document-policy.md`、`docs/architecture.md`、`docs/ui-preview.html`（作成時）、`docs/design/`、`docs/usecases/` | 製品用ルート文書は共通版を使い、拡張のルートには生成案内の `README.md` だけを置く。参照実装の仕様・設計は各拡張の `reference/docs/` に置く。 |
| 技術固有のコード・設定・`docs/architecture-*.md` | 各拡張の `reference/` に置き、生成時に製品ルートへアプリ一式をコピーする（`docs/` と `README.md` を除く）。`reference/` は元のまま残す。 |

ルートの [docs/usecase-examples.md](docs/usecase-examples.md) は保守者向けのユースケース・シナリオの注釈付き記述例で、React 拡張の「メモを作成・編集して保存する」を転記しています。生成先には配置しません。スキルの文書構造または転記元のユースケース文書を変更した場合は、記述例と注釈も合わせて更新します。

共通側を変更した際は、同一変更内で各拡張側への影響を確認します。各拡張の `reference/docs/project.md` は必須項目・文書構造の変更を必要最小限で反映し、固有内容は維持します。

`wails-template/` と `react-template/` は拡張ディレクトリ単体では実行・配布・文書検査を行わず、生成先のルートと `reference/` で開発・検証して保守変更を `reference/` の正本へ反映します。source の `react-dotnet-template/` と `wpf-template/` のルート `mise.toml` はツール導入と製品文書検査を担当し、アプリの全タスクは `reference/mise.toml` に置きます。生成先ルートは製品アプリ一式と `setup`・`dev`・`build`・`verify` を含むタスクを持ち、`reference/` はサンプル専用タスクを持ちます。Visual Studio の F5 は製品ルートの `<製品名>.slnx` と、React・.NET は `backend/<製品名>.csproj`、WPF は `app/<製品名>.csproj` を使用します。参照用には `reference/App.slnx` と、それぞれ `reference/backend/App.csproj`、`reference/app/App.csproj` を使用します。source の各 `check:docs` は共通の `template/` と拡張側を一時生成先へ配置し、それぞれ製品文書と参照文書を検査します。source のアプリの build・test は `reference/` で実行します。source の package はルートの `LICENSE` を使います。共通の文書・検査資材を拡張側へ複製せず、採用先では生成先の `scripts/doc_check.py` と `LICENSE` を使います。生成物や依存取得物はコミットしません。生成によって参照実装の仕様合意や未実施の検証が完了したとは扱いません。

生成後のプロジェクト文書・実装・設定・DB移行履歴は採用先が管理し、初期雛形との全文同期は行いません。継続更新する規則は既存標準に集約し、必要な書式移行はコミットメッセージに記載します。依存ロックは再現に必要な配布資材として、生成先で検証したものを正本に保存します。

## 版の管理

文書セットの版はコミットハッシュで管理し、文書に版番号を記載しません。`template/docs/standards/` の標準を変更した場合は、同一変更内で `python template/scripts/doc_check.py --print-hashes template` の出力により `template/scripts/doc_check.py` の `EXPECTED_HASHES` を更新します。

## 変更時の確認

- `python template/scripts/doc_check.py template` を実行し、全6判定が NG なく通ること。決定履歴・承認記録・検証表がなく、現在の仕様と確認手順が正本に集約されていることをレビューする。利用者の判断を要する点だけを会話で確認し、静的検査で承認済みとは判定しない。
- ルート README 第2節の導入手順（PowerShell と bash の両方）を一時ディレクトリで実行し、`template/` の全ファイルと LICENSE が正しく配置されること。
- `template/` 配下の Markdown 合計行数（スクリプトと `.agents/skills/usecase-docs/assets/` の雛形を除く）が 450 行以下であること。
- テンプレート全文に、対象全体の静的な画面案と目的別の一覧を除き、未着手の他ユースケースへの実装の横展開を許可する記述（「独立した機能」「先行して進め」等）が含まれていないこと。
- 共通側や共有生成処理を変更した場合は全拡張、拡張固有の差分を変更した場合は対象拡張の初期状態を一時ディレクトリへ生成します。隠しファイルを含む配置、拡張側の上書き、共通ファイルと LICENSE の一致、既存出力先の拒否を確認し、生成先で `python scripts/doc_check.py .` が NG なく通ることを確認します。固有文書と共通規則の整合性もレビューします。
- 拡張の実装を変更した場合は、生成先ルートと `reference/` の双方で、Wails は `mise run verify`、React は `npm run verify`、React・.NET と WPF は `mise run verify` を実行し、実機確認の範囲と分けて報告します。WPF のネイティブ UI・配布の確認は参照実装の実行手順に従い、通常のビルド・テストと分けて報告します。共通側や生成内容・共通継承の確認は、引き続き生成先で行います（文書・生成のみの変更ではアプリ全体の検証を必須とせず、未実施の検証を明記）。
