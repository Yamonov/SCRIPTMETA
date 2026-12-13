# SCRIPTMETA 実装ガイド

スクリプトを作成・編集する場合は、公開中の SCRIPTMETAKit の[メタデータ記述ガイド](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/MetadataAuthoring.md)を参照してください。JSX と AppleScript の記述例が含まれています。

## アプリケーションへの組み込み

| 確認したいこと | 参照先 |
| --- | --- |
| 読み取りと保存で異なる条件、既定言語、パスワード | [メタ項目の必須条件と関係](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/MetadataFieldRules.md) |
| 言語の優先順、タグの重複と継続行 | [Tags and metadata localization](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/TagsLocalization.md) |
| 翻訳の追加、既定言語の変更、空欄の保持 | [Multilingual editing API](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/LocalizationEditingAPI.md) |
| 独自項目の指定読み取り、検証、保存 | [独自拡張タグ仕様](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/CustomMetadataFields.md) |
| Swift からの設定、解析、編集、変更通知 | [Swift application API](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/SwiftApplicationAPI.md) |
| 更新確認用の記述 | [配布先の記述例](SCRIPTMETA.md#配布先の記述例) |

## SCRIPTMETAKit 2.1.3 を組み込む場合

以下は [2.1.3 の Swift API](https://github.com/Yamonov/SCRIPTMETAKit/blob/2.1.3/docs/SwiftApplicationAPI.md) に対応します。ここで扱う設定はアプリ側で指定します。スクリプトに新しいタグを追加する必要はありません。

### エイリアスと更新確認

同じスクリプトを実ファイルとエイリアスの両方から参照する場合、Kit は解決済みの絶対パス、`Script-ID`、`Version`、`Meta-URL` のすべてが一致する項目について、1 回の更新確認の中で処理を共有します。同じ名前や同じ `Script-ID` だけで別のファイルをまとめることはありません。

既定では元のパスごとに進捗が届きます。確認処理ごとに 1 行だけ表示したい場合は、ワークスペースの作成時に次の設定を使います。

```swift
var configuration = ScriptMetaKitWorkspaceConfiguration()
configuration.groupUpdateProgress = true
let workspace = ScriptMetaKitWorkspace(configuration: configuration)
```

この場合、進捗の `itemID` には各グループの最初のパスが入り、`completedItems` と `totalItems` はグループ単位になります。`failed_item` の時点で失敗した項目は完了数に含まれているため、完了数に 1 を足すと表示がずれます。

例えば、同じ実体への 2 経路で配布情報を取得できなかった場合、集約した進捗の失敗は 1 件で、`failuresByItemID` の記録は 2 件です。結果の辞書と `updateCheckResult.operation` は元のパス単位です。`ScriptMetaScanResult.operation` は走査の集計です。

### フォルダごとの更新とキャッシュ

- `refreshDirtyRoots` の結果には、監視を一時停止した登録フォルダは含まれません。一時停止中のフォルダを表示する場合は、キャッシュを明示的に読み出します。
- 一部のフォルダや表示を更新した後も、対象外の表示に必要な更新は保留されます。対象外の項目を削除済みとして扱わないでください。
- メモリキャッシュを無効にすると、ワークスペースは永続キャッシュの読み書きも行いません。

### バックアップと復元

初回のバックアップは `ScriptMetaBackupGeneration.isInitial` で判定します。履歴に欠番がある場合、現存する最古の世代が初回とは限りません。

- 復元前の状態をバックアップに残す場合は `restoreScriptMetaBackup` を使います。
- `restoreInitialScriptMetaBackup` は初回の状態に復元した後、バックアップ履歴を消去します。復元と履歴の消去の両方について利用者の確認を得てから、初回の世代 ID を渡してください。
- 新しい記録は長さと SHA-256 で検証されます。ハッシュのない旧記録では長さだけを検証できます。

## 旧版の資料

旧版の実装を保守する場合は [v1.4 向けの実装ガイド](legacy/1.4/SCRIPTMETA_AI_IMPLEMENTATION_GUIDE.md) を参照してください。
