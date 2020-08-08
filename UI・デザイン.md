- Flutter Studio
  - FlutterのUIをドラッグ&ドロップでデザインして、ソースコードも見ることができます。
  - https://flutterstudio.app/
  - <img src="https://user-images.githubusercontent.com/60842594/89713325-faf56580-d9d1-11ea-8de3-4acf247b59af.png" width="80%">

- Widget catalog
  - Flutterでは、UIを全部Widgetで表現します。公式でたくさんのWidgetがサポートされています。
  - https://flutter.dev/docs/development/ui/widgets

- Flutter Gallery
  - MATERIAL、CUPERTINO、スタイルなどのデモとコードを確認できます。
  - https://gallery.flutter.dev/
  - <img src="https://user-images.githubusercontent.com/60842594/89713389-6b9c8200-d9d2-11ea-8d60-965774dc4a7e.png" width="80%">

- cupertino_icons
  - Material Design準拠のMaterial Iconの場合であれば、公式のIcon一覧から気に入ったアイコンの名前を使えば良いので楽ですが、十分とは言えない。
    - https://pub.dev/packages/cupertino_icons
  - <img src="https://user-images.githubusercontent.com/60842594/89713463-c33aed80-d9d2-11ea-8500-66da975c6483.png" width="80%">
    - アップデート手順は以下に記載
    - https://github.com/flutter/flutter/wiki/Updating-Material-Design-Fonts
    - IconDataクラスを使って呼び出すと便利
```
Icon(
  IconData(
    0xf394,
    fontFamily: CupertinoIcons.iconFont,
    fontPackage: CupertinoIcons.iconFontPackage,
  ),
),
```

- タブレット（レスポンシブ）対応
  - LayoutBuilderクラスを使用する
    - maxWidthが幅のブレークポイントより大きい場合は、左側にリストがある行を持つScaffoldオブジェクトを返すことができます。またユーザーが電話を回転させたりすると、ビルド機能が実行されます。MediaQuery.of（）メソッドを使用することで、現在のアプリのサイズ、向きなどがわかります。
  - https://flutter.dev/docs/development/ui/layout/responsive

