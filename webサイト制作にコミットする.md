# webサイト制作にコミットする

[webサイト](https://kamonohashi.ai)を編集するために必要な情報を書きます。

## ブランチ構成
ブランチ構成は大きく分けて2種類あります。
- ソースコート+ サイト生成用ブランチ
各該当バージョンのブランチでドキュメントを執筆したり、webサイトのレイアウトを変更したりします。

- デプロイ用ブランチ
上記ソースコード+サイト生成用ブランチ(mdブランチ)で生成したサイト(_/siteディレクトリ以下)をコピペしています。
こちらの内容が、各バージョンのサイトとしてデプロイされています。

### 各バージョンごとのブランチ
|バージョン\用途 |ソースコード+サイト生成用ブランチ  |デプロイ用ブランチ  |
|---|---|---|
|最新  |master |latest  |
| v1.1.0 |md/v1.1.0  |v1.1.0  |
| v1.0.3 |md/v1.0.3  |v1.0.3  |
| v1.0.2 |md/v1.0.2  |v1.0.2  |
| v1.0.1 |md/v1.0.1  |v1.0.1  |
| v1.0.0 |md/v1.0.0  |v1.0.0  |

## 編集する
1.GitHub画面右上のForkボタンを押してForkし、{{your GitHub account}}/websiteのようなリポジトリを作ります
2. {{your GitHub account}}/kamonohashiをローカルにcloneします
3. ブランチを切ります
4.編集したいバージョンのブランチに移動します。

(例)
```
git checkout md/v1.0.3
```

5.編集したいページ(.mdファイル)を作成または編集します。

6.サイトを生成します
jekyllがない場合
```
gem install bundler jekyll
```
を行ってください。

```
bundle exec jekyll clean
bundle exec jekyll serve
```
http://localhost:4000
にアクセスし、変更を確認します。


7.コミットします
(例)
```
git commit -m "#対応するIssue番号"
```

8.push します
(例)
```
git push {{your GitHub account}}/website md/v1.0.3
```

9.修正を出したいバージョンのブランチ(上記ブランチ構成参照)にPullRequestを出します。
プルリクエストの詳細な方法は[こちら](https://github.com/KAMONOHASHI/kamonohashi/wiki/Fork-and-PR)を参照してください。
