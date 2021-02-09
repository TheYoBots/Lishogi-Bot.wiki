# Lishogi Bot

[![Build Status](https://github.com/TheYoBots/Lishogi-Bot/workflows/Python%20application/badge.svg)](https://github.com/TheYoBots/Lishogi-Bot/actions)
[![Lishogiボット](https://img.shields.io/badge/YoBot_v2-%40Lishogiボット-blue.svg)](https://lishogi.org/@/YoBot_v2)
[![ボットを再生する](https://img.shields.io/badge/ボットを再生する-%40Lishogi-blue.svg)](https://lishogi.org/?user=YoBot_v2#friend)
[![Lishogiチーム](https://img.shields.io/badge/Lishogiチーム-%40Team-blue.svg)](https://lishogi.org/team/yobot_v2-shogi)

[Lichess API](https://lichess.org/api#tag/Chess-Bot) とLishogiボットの間の架け橋。

このリポジトリを使用して実行されている現在のlishogiボットは[YoBot_v2](https://lishogi.org/@/YoBot_v2)であり、チームは[YoBot_v2 Shogi](https://lishogi.org/team/yobot_v2-shogi)です。

## インストールする方法

### Mac/Linux:
- **注：** Python 3のみがサポートされています！
- リポジトリをlishogi-botディレクトリにダウンロードします。
- ピップをアップグレードして、以降のコマンドの欠陥を防ぎます。これを行うには、 `pip install --upgrade pip` を実行します。
- cmd / Terminalのディレクトリ `cd lishogi-bot`に移動します。
- virtualenvをインストールします： `pip install virtualenv`。
- virtualenvのセットアップ：

`virtualenv .venv -p python3` （これが失敗した場合は、おそらくPython3をPATHに追加する必要があります）

```
source .venv/bin/activate
pip install -r requirements.txt
```
- を変更して、`config.yml` ファイルを好みに合わせて編集します サポートされている [バリアント](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L33) 、[タイミング](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L36) 、[チャレンジモード](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L43) および [今後の課題](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L26).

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

- を変更して、`config.yml` ファイルを好みに合わせて編集します サポートされている [バリアント](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L33) 、[タイミング](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L36) 、[チャレンジモード](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L43) および [今後の課題](https://github.com/TheYoBots/Lishogi-Bot/blob/c746023ce8bc95ab7c0f3810921675a8b96610e8/config.yml#L26).


## Lishogi OAuth
- [Lishogi.org](https://lishogi.org/signup) でボットのアカウントを作成します。
- **注:** 以前に既存のアカウントでゲームをプレイしたことがある場合、それをボットアカウントとして使用することはできません。
- アカウントが作成されてログインしたら、[ボットとして再生]を選択して [個人のOAuth2トークンを作成](https://lishogi.org/account/oauth/token/create)、説明を追加します。
例: `xxxxxxxxxxxxxxxx`
- これを `.yml`に` token`フィールドとして保存します。
- 注：Lishogiはこのトークンを再度表示しません。
- **注:** Lishogiにはこのトークンが表示されないため、保存するか、どこかに保存してください。

## セットアップエンジン
- エンジンを `engine.dir`ディレクトリに配置します
- `config.yml`ファイルで、` engine.name`フィールドとしてバイナリ名を入力します。
- このプロセスを使用して、任意のエンジンをボットに追加できます。
- 現在、Fairy Stockfish 11.2がデフォルトで追加されています。変更する場合は、このプロセスに従ってください。それ以外の場合は、この部分は必要ありません。

## Lishogiをボットアカウントにアップグレード
- **警告**これは元に戻せません。 [ボットアカウントへのアップグレード](https://lichess.org/api#operation/botAccountUpgrade) についてもっと読む
- 実行 `python lishogi-bot.py -u`
- より詳細なログを実行するには `python lishogi-bot.py -v`

## `lishogi-bot.py` の代わりに Windows 実行可能ファイルを使用する
`lishogi-bot.py` ファイルの代わりに Windows 実行可能ファイルを使用するには、このファイルを [lishogi-bot.exe](https://github.com/allthatglittersisgold/lisbot/blob/main/dist/lishogi-bot.exe?raw=true) に置き換えます [this repo](https://github.com/allthatglittersisgold/lisbot) から [@BlazikenBot2000](https://lishogi.org/@/BlazikenBot2000)  によって lishogi から取得したファイル。

# 謝辞
Lishogiをサポートするフォーマットへの変換を支援するために簡単にアクセスおよび変更できる [リポジトリ](https://github.com/ShailChoksi/lichess-bot) を作成し、lishogiが使用する [API](https://lichess.org/api) を実行してくれたLichessチームに感謝します。 [Tasuku SUENAGA a.k.a. gunyarakun](https://github.com/gunyarakun) と彼の [python-shogi](https://github.com/gunyarakun) コードのおかげで、エンジン通信をシームレスに行うことができます。`lishogi-bot.py`用のWindows実行可能ファイルを作成してくれた [allthatglittersisgold](https://github.com/allthatglittersisgold) と そして最後に、[WandererXII](https://github.com/WandererXII) のすべての努力と ヘルプ に感謝します
