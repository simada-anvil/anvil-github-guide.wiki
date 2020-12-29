## Git for WindowsでのGitの使い方
Git for WindowsはGitの標準アプリケーションなので、  
基本のGitコマンドを使用してのコマンドライン操作が主になります。  
GUIツールを使うと意識しなくなりがちですが、  
GUIがインストールされていないLinuxなどでGitを使う場合などは否応なく必要になりますので  
一度は覚えておきましょう。<br><br>
以下はコマンドラインで作業しますので、Windowsコマンドプロンプトか  
インストール時の設定でPATH変数設定を行わなかった場合は、  
Git bash(Git for windows同梱のlinuxライクのコマンドラインツール)でも構いません。  

<br>

## 初期設定
コミットする際に公開用のメールアドレスとユーザ名を求められるので予め設定しておきます。  
ちなみにここで設定するメールアドレスは特に認証とかに使用する物ではないので適当でよいです。<br><br>
※逆に公開のクラウドサービス等にプッシュするとアドレスがWeb上に公開されてしまうので適当の方がいいです。  
　ユーザ名はある程度特定できる名前がいいと思います。（だれだかわからないので<br><br>

* 実行コマンド
```
git config --global user.email "hogehoge@hoge.ne.jp"
git config --global user.name "imada"
```
<br>

## 1.ローカルリポジトリを作成しよう
Gitを使用するサーバーを建てる際も個人で使用する際も、まずローカルリポジトリが必要になります。<br><br>

> ### リポジトリとは？
> ファイルやディレクトリ(フォルダ)の状態を記録する場所です。  
> 保存された状態は、内容の変更履歴として格納されています。  
> 変更履歴を管理したいディレクトリをリポジトリの管理下に置くことで、  
> そのディレクトリ内のファイルやディレクトリの変更履歴を記録することができます。
<br>

### 1.1. リポジトリを作成したいディレクトリに移動します。
下記は私の環境の場合で、任意で作りたいディレクトリに書き換えてください。  

```
E:                    ※Eドライブに作成したかったのでEドライブに移動した。Windowsはcdコマンドでドライブ移動できないので。
cd E:\text\anvil-github-guide
```

### 1.2. リポジトリの作成
下記コマンドを実行することでGitリポジトリが作成されます。
```
git init
```

## 2. ファイルをコミットしよう。
リポジトリディレクトリ内にファイルを置いてコミットしてみましょう。  

> ### コミットとは
>   ファイル等の作成、更新を履歴登録するためのコマンドです。  
>   他のバージョン管理システムでも大体通用しますので、共通語として覚えておきましょう。
<br>

### 2.1. 置いたファイルの状態を確認してみよう。
```
git status
```
　実行すると下記のようにリポジトリで変更されたファイルの一覧が表示されます。
```
Changes not staged for commit:　※変更ファイル一覧　
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

Untracked files:  ※追加ファイルの一覧
  (use "git add <file>..." to include in what will be committed)
        wiki/image/testFile.txt
```
<br>

### 2.2. 置いたファイルをインデックスに追加しよう。
リポジトリにコミットする前にコミット対象として追加する必要があります。  
コミット対象の事をインデックスと言います。  
ちなみにこの作業は既に追加済みのファイルも行う必要があります。（コミット対象ファイルを選択できるようにするための機能<br><br>
下記を実行することでインデックスにファイル追加できます。
<br>
```
git add wiki/image/testFile.txt
```
<br>

* インデックスの追加後のリポジトリの状態を確認してみましょう。

```
>git status
~
Changes to be committed:　　　　　　　※インデックスに追加したファイル
  (use "git restore --staged <file>..." to unstage)
        new file:   wiki/image/testFile.txt

Changes not staged for commit: 　　　　※未追加のファイル
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md
```
