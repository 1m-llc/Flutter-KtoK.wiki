# ウィジェット構成

<img src="https://user-images.githubusercontent.com/60842594/89091916-55962c80-d3e8-11ea-8f9c-a620080b1c14.png" width="30%">

### 継承クラス：StatelessWidget<br>

class StatelessApp extends StatelessWidget<br>
　@override<br>
　Widget build(BuildContext context) {<br>
　　return YYYApp(title: 〇〇, home: 〇〇);<br>
　}<br>
}<br>

### ウィジェット設定：StatelessApp(title:〇〇, home:〇〇)

return new StatelessApp(<br>
　title: 'Flutter-KtoK',<br>
　home: Text('Hello Flutter!', style: TextStyle(fontSize:16.0),),<br>
);<br>

### 画面土台：Scaffold(appBar:〇〇, body:〇〇)

StateXXXWidget<br>
　∟StatelessApp<br>
　　∟Scaffold<br>
　　　∟appBar<br>
　　　∟body<br>
