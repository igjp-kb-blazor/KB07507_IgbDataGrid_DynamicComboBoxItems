# IgbDataGrid – 行のデータに応じてコンボボックス列の中身（選択肢）を動的に変える方法

IgbDataGrid のコンボボックス列で、行のデータに応じてドロップダウンの選択肢を動的に変えるサンプルです。
IgbDataGrid の `CellEditStarted` イベントで、イベント引数の `Column` を `IgbComboBoxColumn` にキャストし、その `DataSource` を編集中の行に合う内容に書き換えます。Blazor WebAssembly 版と Blazor Server 版の 2 つのプロジェクトが入っています。

詳しい解説は、KB 記事「[IgbDataGrid – 行のデータに応じてコンボボックス列の中身（選択肢）を動的に変える方法](https://kb.jp.infragistics.com/?p=7507)」を参照してください。

## ポイント

- [Index.razor (WebAssembly 版)](KB7507_WebAssembly_SampleApp1/KB7507_WebAssembly_SampleApp1/Pages/Index.razor): `OnCellEditStarted` で、編集中の行の地方 (`Region`) に合う都道府県だけを、コンボボックス列 (`IgbComboBoxColumn`) の `DataSource` に設定し、`InvalidateVisibleRowsAsync` で再描画します。
- [Index.razor (Server 版)](KB7507_Server_SampleApp1/KB7507_Server_SampleApp1/Pages/Index.razor): 同じ処理を Blazor Server で実装したものです。

## 実行方法

Visual Studio でソリューション `KB7507_WebAssembly_SampleApp1/KB7507_WebAssembly_SampleApp1.sln` (Blazor WebAssembly 版) または `KB7507_Server_SampleApp1/KB7507_Server_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0 で、NuGet パッケージ `IgniteUI.Blazor` 21.2.22 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
