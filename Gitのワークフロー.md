# [GitHubフロー](https://qiita.com/mint__/items/bfc58589b5b1e0a1856a)を採用する

masterはリリース用にする。  
開発時は開発用ブランチを切って、開発途中の内容はその中に変更を行う。  
開発用ブランチの命名規則は「日付/開発者名/内容」。（例：`1019/qqhann/create-static-pages`）  
変更は必ずPR（プルリク）を開いてレビューしてもらう。レビュー後マージする．  

# ローカルにないブランチにcheckoutする方法

例：
```
$ git fetch
remote: Enumerating objects: 100, done.
remote: Counting objects: 100% (100/100), done.
remote: Compressing objects: 100% (32/32), done.
remote: Total 68 (delta 35), reused 63 (delta 31), pack-reused 0
Unpacking objects: 100% (68/68), done.
From https://github.com/enpitut2018/collatter
 * [new branch]      1107/understand_rails -> origin/1107/understand_rails
   ce3c018..eb566c9  master                -> origin/master
```
`git fetch`をする．
ローカルにないブランチ`origin/1107/understand_rails`が表示されている．
```
$ git checkout origin/1107/understand_rails
```
これでチェックアウトできる．


---
### 旧参考資料
#### developブランチを初めてローカルに落とすとき
https://sessan.hatenablog.com/entry/2012/11/04/132746

#### その他 gitの学習資料
https://github.com/takanabe/introduction-to-git/blob/master/README.md