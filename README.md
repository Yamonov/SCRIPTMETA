# SCRIPTMETA

スクリプトに名前、説明、バージョンなどを記述するためのメタデータ形式です。配布情報を用意すると、Scripta! や ACEMenu Plus から更新を確認できます。

**[スクリプトの書き方と記述例を読む](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/MetadataAuthoring.md)**

記述ガイドと各項目の仕様は、公開中の [SCRIPTMETAKit](https://github.com/Yamonov/SCRIPTMETAKit) と共有しています。以下のリンクから、Kit と同じ文書を参照できます。

| 目的 | 公開ガイド |
| --- | --- |
| JSX や AppleScript にメタデータを付ける | [基本形、多言語の例、Tags、X タグ](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/MetadataAuthoring.md) |
| 必須項目や項目間の条件を調べる | [メタ項目の必須条件と関係](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/MetadataFieldRules.md) |
| 名前や説明を複数の言語で表示する | [Tags と多言語表記](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/TagsLocalization.md) |
| 独自の管理項目を追加する | [独自拡張タグ仕様](https://github.com/Yamonov/SCRIPTMETAKit/blob/main/docs/CustomMetadataFields.md) |
| アプリから読み取り、検証、編集を行う | [実装ガイド](SCRIPTMETA_AI_IMPLEMENTATION_GUIDE.md) |

## 更新確認に対応するには

スクリプト本体には `Script-ID`、`Version`、`Meta-URL` を記述します。配布先には同じ `Script-ID` の配布情報を用意します。更新の確認後、利用者が配布ページで内容を確認し、手動で導入します。

[スクリプト本体と配布先の記述例](SCRIPTMETA.md#配布先の記述例)では、1 本の JSX とその配布情報を対にして示しています。

## SCRIPTMETAKit 2.1.3 での変更

スクリプト本体と配布先の記述形式は SCRIPTMETA 2.1 のままです。既存のメタデータを書き換える必要はありません。アプリ開発者向けの[実装ガイド](SCRIPTMETA_AI_IMPLEMENTATION_GUIDE.md)に、更新確認の進捗をまとめる方法、フォルダごとのキャッシュの扱い、初回バックアップの復元方法を追加しました。

## 版を指定して読む

- [SCRIPTMETA 2.1 記述ガイドと配布先の記述例](SCRIPTMETA.md) は、[SCRIPTMETAKit 2.1.3](https://github.com/Yamonov/SCRIPTMETAKit/tree/2.1.3) の記述ガイドに配布先の例を加えたものです。
- 旧版の動作を調べる場合は [v1.4 仕様](legacy/1.4/SCRIPTMETA.md) と [v1.4 実装ガイド](legacy/1.4/SCRIPTMETA_AI_IMPLEMENTATION_GUIDE.md) を参照してください。
