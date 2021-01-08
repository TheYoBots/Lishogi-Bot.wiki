# Lishogi Bot
[Lichess API](https://lichess.org/api#tag/Chess-Bot) とLishogiボットの間の架け橋。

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

`./.venv/Scripts/activate` (`.\.venv\Scripts\activate`は管理者モードのcmdで機能するはずです）（これはWindowsでは機能しない可能性があります。この場合、最初に “Set-ExecutionPolicy RemoteSigned” を実行し、そこで “Y” を選択する必要があります [管理者としてPowershellを実行する必要がある場合があります] 。

