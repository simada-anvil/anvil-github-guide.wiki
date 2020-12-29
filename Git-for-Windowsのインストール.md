## Git for Windowsとは？
GitをWindowsで利用する為の基本的なツール群です。  
これをインストールすることでGitの全機能を利用することが可能です。  
ただこれだけでは機能としては使いづらいため、外部ツールなどを挟んで使用する場合が多いです。  
  
外部ツールを使用する場合もそれらのツールがGit for Windowsの機能を利用して動く場合が多い為、  
Gitを使う場合はほぼほぼ最初にインストールすることになると思います。<br><br>

## 1. Git for Windowsのダウンロード
下記サイトにアクセスし、Git for Windowsをダウンロードしてください。<br><br>
[Git For Windows](https://gitforwindows.org/)<br><br>
※下記をクリックすることでダウンロードが始まります。  
<img src="https://github.com/simada-anvil/anvil-github-guide/blob/main/wiki/image/GitForWindowsDownLoad.png" width="30%" alt="ダウンロードが始まります。">
<br><br>

## 2. Git for Windowsのインストール
ダウンロードされたインストーラー↓を起動してください。  
始まった後は「2-1.」「2-2.」以外はNextで進めて大丈夫です。
<br><br>
<img src="https://github.com/simada-anvil/anvil-github-guide/blob/main/wiki/image/GitForWIndowInstallStart.png" width="60%" alt="インストールが始まります。">
<br>

### 2-1.環境変数の設定有無  

GitをOS環境変数に追加するかどうかの設定です。  
環境変数に追加することでコマンドプロンプトやPowerShellでもGitが使用できるようになります。<br><br>

* 2番目の「Git from the command line and also from 3rd-party software」を選択してください。  
<img src="https://github.com/simada-anvil/anvil-github-guide/blob/main/wiki/image/GitForWIndowsBash.png" width="30%" alt="環境変数追加"><br><br>
※1番目の設定を選択するとGit for windowsに同梱されているツール(Git Bash)のみで使用可能になります。  
環境変数に追加したくない(複数のGit環境をインストールするとか)時は使うことがあると思います。
<br><br>


### 2-2.チェックアウト、コミット時の改行設定  

当設定が何かというとチェックアウト(ソース変更時)とコミット時(ソースの履歴作成時)に  
改行コードを Lf(Linux方式)に統一するかどうかの設定です。<br><br>
複数人で使用する場合は必ず設定を統一にしておかないと面倒な事になります。
今回は設定3で統一することにします。<br><br>

* 3番目の「Checkout as-is, commit as-is」を選択してください。  
<img src="https://github.com/simada-anvil/anvil-github-guide/blob/main/wiki/image/GitForWindowsNoCrLf.png" width="30%" alt="環境変数追加"><br><br>

1. Checkout Windows-style, commit linux-style line endings  
ソース変更時にCrlfに全変換し、コミット時にlfに変換する設定です。  

2. Checkout as-is, commit linux-style line endings  
ソース変更時はそのまま、コミット時にlfに変換する設定です。  

3. Checkout as-is, commit as-is  
どちらもそのまま。
 
<br>

### 2-3.インストール完了
以降はNextで進めて大丈夫で、下記が表示されたらインストール完了です。  
<img src="https://github.com/simada-anvil/anvil-github-guide/blob/main/wiki/image/GitForWindowsEnd.png" width="30%" alt="環境変数追加"><br><br>