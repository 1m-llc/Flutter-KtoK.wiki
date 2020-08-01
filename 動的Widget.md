# 完成形

<img src="https://user-images.githubusercontent.com/60842594/89101727-818fcd00-d43d-11ea-850f-c373b1ae47bb.png" width="30%">

# 構成

<img src="https://user-images.githubusercontent.com/60842594/89092430-bfb0d080-d3ec-11ea-87a8-6eade7bdcc31.png" width="30%">

# ソースコード

main.dart

```
import 'package:flutter/material.dart';

// StatefulAppを実行
void main() => runApp(StatefulApp());

// StatelessAppクラス
class StatefulApp extends StatelessWidget {

  // 現在時刻を初期設定する
  final String now = DateTime.now().toString();

  // Widgetをビルドする
  @override
  Widget build(BuildContext context) {
    return MaterialApp( // マテリアルアプリ
      title: 'Flutter-KtoK', // タイトル
      home: StatefulPage(now: this.now), // StatefulPageクラス
    );
  }
}

// StatefulPageクラス
class StatefulPage extends StatefulWidget {
  // 現在時刻
  final String now;

  StatefulPage({this.now}): super();

  @override
  _StatefulPageState createState() => new _StatefulPageState();
}

// _StatefulPageStateクラス
class _StatefulPageState extends State<StatefulPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Flutter-KtoK'),),
      body: Text(widget.now, style: TextStyle(fontSize: 32.0),),
    );
  }
}
```
