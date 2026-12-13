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

旧版の実装を保守する場合は [v1.4 向けの実装ガイド](legacy/1.4/SCRIPTMETA_AI_IMPLEMENTATION_GUIDE.md) を参照してください。
