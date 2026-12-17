# XamDataGrid: Ctrl + マウスホイール操作でグリッドを拡大縮小する

XamDataGrid を、Ctrl キーを押しながらのマウスホイール操作で拡大縮小するサンプルです。
添付プロパティ `MouseWheelZooming` が `PreviewMouseWheel` を処理して倍率を更新し、その倍率をセル領域とヘッダー領域の `LayoutTransform` (`ScaleTransform`) にバインドします。

詳しい解説は、KB 記事「[XamDataGrid: Ctrl + マウスホイール操作でグリッドを拡大縮小する](https://kb.jp.infragistics.com/?p=5257)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataGrid_Zoom/MainWindow.xaml): `FieldLayoutSettings` の `DataRecordCellAreaStyle` と `HeaderLabelAreaStyle` に、`ScaleTransform` を設定する `Style` を指定しています。
- [MainWindow.xaml.cs](XamDataGrid_Zoom/MainWindow.xaml.cs): 添付プロパティ `IsEnabled`、`ZoomAmount`、`ZoomMinimum`、`ZoomMaximum` を持つ `MouseWheelZooming` クラスです。Ctrl キーを押したホイール操作で倍率を 0.2 から 4.0 の範囲で変えます。

## 実行方法

Visual Studio でソリューション `XamDataGrid_Zoom.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework v4.7 で、Infragistics WPF 20.2 のアセンブリを参照します。これらのアセンブリは NuGet ではなく、Infragistics 製品のインストールによる参照です。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
