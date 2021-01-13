# Lishogi Bot

[![Lishogiボット](https://img.shields.io/badge/YoBot_v2-%40Lishogiボット-blue.svg)](https://lishogi.org/@/YoBot_v2)
[![ボットを再生する](https://img.shields.io/badge/ボットを再生する-%40Lishogi-blue.svg)](https://lishogi.org/?user=YoBot_v2#friend)
[![Lishogiチーム](https://img.shields.io/badge/Lishogiチーム-%40Team-blue.svg)](https://lishogi.org/team/yobot_v2-shogi)

[Lichess API](https://lichess.org/api#tag/Chess-Bot) とLishogiボットの間の架け橋。

このリポジトリを使用して実行されている現在のlishogiボットは[YoBot_v2](https://lishogi.org/@/YoBot_v2)であり、チームは[YoBot_v2 Shogi](https://lishogi.org/team/yobot_v2-shogi)です。

## インストールする方法

### Mac/Linux:
- **注：** Python 3のみがサポートされています！
- リポジトリをlishogi-botディレクトリにダウンロードします。
- cmd / Terminalのディレクトリ `cd lishogi-bot`に移動します。
- virtualenvをインストールします： `pip install virtualenv`。
- virtualenvのセットアップ：

`virtualenv .venv -p python3` （これが失敗した場合は、おそらくPython3をPATHに追加する必要があります）

```
source .venv/bin/activate
pip install -r requirements.txt
```
- `config.yml.default`を` config.yml`にコピーします。
- 将棋を再生したいので、 `.yml`ファイルを編集します。

### Windows:
- **注：** Python 3のみがサポートされています！
- Pythonをお持ちでない場合は、こちらからダウンロードできます: (https://www.python.org/downloads/). インストールするときは、"add Python to PATH" を有効にしてから、カスタムインストールに移動します （これは必要ないかもしれませんが、一部のコンピューターでは他の方法では機能しません）そして最後を除くすべてのオプション（特に「すべてのユーザーにインストール」）を有効にします。 "C:\Python\" のように、スペースのないパスにPythonをインストールすることをお勧めします。
- コマンドを入力するには、PowerShellを使用することをお勧めします。
- スタートメニューに移動し、"PowerShell" と入力します（cmdを使用することもできますが、機能しない場合があります）。
- 次に、pipをアップグレードする必要がある場合があります。 PowerShellで  `python -m pip install --upgrade pip`を実行します。
- リポジトリをlishogi-botディレクトリにダウンロードします。
- PowerShellのディレクトリに移動します: `cd [folder's adress]` (様 "cd C:\shogi\lishogi-bot")
- virtualenvをインストールします: `pip install virtualenv`。
- virtualenvのセットアップ：

`virtualenv .venv -p python` （これが失敗した場合は、おそらくPython3をPATHに追加する必要があります）

`./.venv/Scripts/activate` (`.\.venv\Scripts\activate`は管理者モードのcmdで機能するはずです）（これはWindowsでは機能しない可能性があります。この場合、最初に “Set-ExecutionPolicy RemoteSigned” を実行し、そこで “Y” を選択する必要があります [管理者としてPowershellを実行する必要がある場合があります] 。スクリプトを実行した後、 “Set-ExecutionPolicy Restricted” を使用して実行ポリシーを元に戻し、 “Y” を押します)

`pip install -r requirements.txt`
- `config.yml.default`を` config.yml`にコピーします。
- 将棋を再生したいので、 `.yml`ファイルを編集します。

## Lishogi OAuth
- [Lishogi.org](https://lishogi.org/signup) でボットのアカウントを作成します。
- 注：以前に既存のアカウントでゲームをプレイしたことがある場合、それをボットアカウントとして使用することはできません。
- アカウントが作成されてログインしたら、[ボットとして再生]を選択して [個人のOAuth2トークンを作成](https://lishogi.org/account/oauth/token/create)、説明を追加します。
例: `Xb0ddNrLabc0lGK2`
- これを `.yml`に` token`フィールドとして保存します。
- 注：Lishogiはこのトークンを再度表示しません。

## セットアップエンジン
- エンジンを `engine.dir`ディレクトリに配置します
- `.yml`ファイルで、` engine.name`フィールドとしてバイナリ名を入力します。
- このプロセスを使用して、任意のエンジンをボットに追加できます。

## Lishogiをボットアカウントにアップグレード
- **警告**これは元に戻せません。 [ボットアカウントへのアップグレード](https://lichess.org/api#operation/botAccountUpgrade) についてもっと読む
- 実行 `python lishogi-bot.py -u`
- より詳細なログを実行するには `python lishogi-bot.py -v`

## ボットアカウントにアップグレードした後にPythonを終了するには
- ` Ctrl + C `を押します
- 終了するまでに時間がかかる場合があります。

# サポートされているチェスの変則チェス
- [標準チェス](https://www.pychess.org/variant/chess)
- [クレージーハウス](https://lichess.org/variant/crazyhouse)
- [Chess960](https://lichess.org/variant/chess960)
- [キングオブザヒル](https://lichess.org/variant/kingOfTheHill)
- [スリーチェック](https://lichess.org/variant/threeCheck)
- [AntiChess](https://lichess.org/variant/antichess)
- [アトミック](https://lichess.org/variant/atomic)
- [大群](https://lichess.org/variant/horde)
- [レーシングキング](https://lichess.org/variant/racingKings)
- [将棋](https://www.pychess.org/variant/shogi)
- [シャンチー](https://www.pychess.org/variant/xiangqi)
- [マークルック](https://www.pychess.org/variant/makruk)
- [シットゥイン](https://www.pychess.org/variant/sittuyin)
- [配置](https://www.pychess.org/variant/placement)
- [カパブランカ](https://www.pychess.org/variant/capablanca)
- [キャパハウス](https://www.pychess.org/variant/capahouse)
- [Sハウス](https://www.pychess.org/variant/shouse)
- [セイラワン](https://www.pychess.org/variant/seirawan)
- **注：**他のバリアントも追加できますが、[Lishogi.org](https://lishogi.org/) では、ボットは[Shogi](https://www.pychess.org/variant/shogi)のみを再生します 変種/将棋. ボットが上記のバリアントを持つ他のWebサイトで再生するように変更を加えることができ、さらに追加することができます。

# 謝辞
[リポジトリ](https://github.com/ShailChoksi/lichess-bot) を作成してくれたLichessチームに感謝します。このリポジトリに簡単にアクセスして変更し、Lishogiをサポートする形式に変換することができます。

Lichessチーム、特にLeelaChessZeroチームと協力してこのAPIを起動してくれたT. AlexanderLystadとThibaultDuplessisに感謝します。Niklas Fiekasと彼の[python-chess](https://github.com/niklasf/python-chess)コードのおかげで、エンジン通信をシームレスに行うことができます。

