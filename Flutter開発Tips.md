## Flutter開発Tips

### Android Studioの使い方

- Flutter開発におけるIDEの使い方の説明から便利な機能の説明まで説明されています。<br>
- https://flutter.dev/docs/development/tools/android-studio
  - プラグインのアップデート方法（Updating the plugins）
  - ツールバーの見方（Running and debugging）
  - <img src="https://user-images.githubusercontent.com/60842594/89710016-937feb80-d9ba-11ea-8d0b-58d6bcc99935.png" width="80%">
  - アプリのパフォーマンスの見方（Show performance data）
  - ショートカットキー（Keyboard shortcuts）
  - チートシート（Tips and tricks）
  - トラブルシューティング（Troubleshooting）

### ホットリロード vs ホットリスタート
- https://flutter.dev/docs/development/tools/android-studio#hot-reload-vs-hot-restart

flutterの開発中の便利機能として、ホットリロードがあります。これは、コードをSaveすると、デバッグ中のアプリがランタイムで更新され、最新のコードが適用される機能です。
一方で、ホットリスタートは、一般的なAndroid/iOSアプリ開発と同じように、アプリをRunし直すことで、最新のコードを適用する方法です。
レイアウト変更などの、軽微な変更はホットリロードが効きますが、変更内容によってはホットリロードが効かない場合もあります。そのような場合は、ホットリスタートを行いましょう。(Android Studioであれば、 Ctrl + rでホットリスタートです)

### 開発・検証・本番環境の切り替え

https://flutter.dev/docs/deployment/flavors