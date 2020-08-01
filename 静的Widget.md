# 完成形

<img src="https://user-images.githubusercontent.com/60842594/89092357-07832800-d3ec-11ea-9107-ec12fd1cf0bb.png" width="30%">

# 構成

<img src="https://user-images.githubusercontent.com/60842594/89102096-d84ad600-d440-11ea-8e7b-1cbd59d421c1.png" width="30%">

# ソースコード

main.dart

```
import 'package:flutter/material.dart';

// StatelessAppを実行
void main() => runApp(StatelessApp());

// StatelessAppクラス
class StatelessApp extends StatelessWidget {

  // Widgetをビルドする
  @override
  Widget build(BuildContext context) {
    return MaterialApp( // マテリアルアプリ
      title: 'Flutter-KtoK', // タイトル
      home: Scaffold( // 画面土台
        appBar: AppBar(title: Text('Flutter-KtoK'),), // アプリバー
        body: Text('Hello Flutter-KtoK', style: TextStyle(fontSize: 32.0),), // メイン部分
      ),
    );
  }
}
```
