## 考察

Googleと提携しており、Flutter開発に特化しているCodemagicが良いと思われる。

## 比較表

||Circle CI|codemagic|bitrise|
|--|--|--|--|
|Flutter対応|○|○|○|
|料金|500ビルド/月まで無料。<br>macOSは有料プラン|500分/月まで無料|Hobbyプランは無料|
|GitHub連携|○<br><a href="https://dev.classmethod.jp/articles/link-github-organization-from-new-ui-of-circleci/">CircleCIの新UIからGitHub Organizationの連携を行いたい</a>|△（beta）|○|
|Slack連携|○|○|○|
|DeployGate連携|○|×？|○|
|リリースビルド|○|○|○|
|いい点|ジョブ作成方法はYAMLです。|Flutter開発に特化しており、ビルドバージョン等が選べる。bitriseより機能が充実している。CodomagicはGoogleと提携してFlutter専門の CI/CDサービスとして開始されただけあって、Flutterを手厚くサポートしています。|Flutterのビルドスクリプトがある。ジョブ作成方法はGUIなのでとっつきやすいと思います。|
|よくない点|-|-|Flutterに関しては後発のよう。デフォルトでFlutterビルドで生成されるのは、.appファイルで.ipaファイルを生成するコマンドはないようです。|
|Getting Start|<a href="https://circleci.com/docs/ja/2.0/getting-started/#section=getting-started">LINK</a>|<a href="https://docs.codemagic.io/getting-started/signup/">LINK</a>|<a href="https://devcenter.bitrise.io/jp/getting-started/getting-started-with-flutter-apps/">LINK</a>|
|公式|<a href="https://circleci.com/ja/" target="_blank">LINK</a>|<a href="https://blog.codemagic.io/getting-started-with-codemagic/" target="_blank">codemagic</a><br><a href="https://blog.codemagic.io/">blog</a>|<a href=" https://www.bitrise.io/" target="_blank">LINK</a>|

<br><br><br>

## Codemagic でモバイルアプリの CI/CD を始めましょう

Codomagic は、Google と提携して Flutter 専門の CI/CD サービスとして開始されただけあって、Flutter を手厚くサポートしています。また、以下の翻訳で示されているように、Flutter に加えて Android ネイティブ、 iOS ネイティブ、React Native のサポートが追加されましたので、既存のそれらのアプリの資産がある場合でも、Codomagic をすべてのアプリに対応する統一した選択肢として検討できるようになりました。また、プライベートリポジトリでもクレジットカード登録なしで使える無料枠が用意されていますので、試用を開始する敷居がとても低いです。公式のドキュメンテーションや公式ブログの内容も、英語ではありますが、まずまず充実していると言えるのではないでしょうか。あらたに Flutter プロジェクトを始める際の CI/CD サービスの選定作業については、Codemagic の試用から始めるのがひとつの無難な選択肢でしょう。

<a href="https://blog.codemagic.io/getting-started-japanese/">引用元記事</a>
