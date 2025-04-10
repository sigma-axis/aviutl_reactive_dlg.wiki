テキスト入力ボックス関連の項目は **`[TextBox]`** セクション以下で設定します．以下の項目があります．

[[機能紹介はこちら](テキスト入力ボックス関連の機能)] [[他の設定項目はこちら](設定ファイルについて)]

# `focus_forward.vkey`, `focus_forward.mkeys`, `focus_backward.vkey`, `focus_backward.mkeys`

[テキスト入力ボックスからフォーカス移動](テキスト入力ボックス関連の機能#テキスト入力ボックスからフォーカス移動)の設定をします．

- `focus_forward.vkey`, `focus_forward.mkeys` で「順方向」のフォーカス移動のショートカットキーを設定します．
- `focus_backward.vkey`, `focus_backward.mkeys` で「逆方向」のフォーカス移動のショートカットキーを設定します．

##  `focus_forward.vkey`, `focus_backward.vkey`

ショートカットキーの「仮想キーコード」を指定します．[[一覧はこちら](https://learn.microsoft.com/ja-jp/windows/win32/inputdev/virtual-key-codes)]

- 例えば `TAB` キーを指定したい場合，「値」に記載されているのが `0x09` なので `.vkey=0x09` のように指定します．

`0` を指定すると機能が無効化されます．

##  `focus_forward.mkeys`, `focus_backward.mkeys`

修飾キー `ctrl`, `shift`, `alt` の 3 つを組み合わせて指定します．[[詳細](修飾キーの指定について)]

##  初期設定

「順方向」は修飾キーなしの `TAB` キー，「逆方向」は `Shift + TAB`.

```ini
forward.vkey=0x09
forward.mkeys=none
backward.vkey=0x09
backward.mkeys=shift
```

# `batch`

[IME入力時の画面更新を一括する機能](テキスト入力ボックス関連の機能#ime入力したときの画面更新を一括にする機能)を有効化・無効化します．

`0` で無効，`1` で有効です．

##  初期設定

有効．

```ini
batch=1
```

# `tabstops_text`, `tabstops_script`

テキスト入力ボックスの [`TAB` 文字の幅を指定](テキスト入力ボックス関連の機能#tab-文字の幅を調整できる機能)できます．

- `tabstops_text` がテキストオブジェクトの入力ボックス，`tabstops_script` がスクリプト制御などの入力ボックスの設定です．
- `-1` を指定するとデフォルト値のままです（このプラグインによる介入もしません）．
- Windows のデフォルト値は `32` です．

最小値は `-1`, 最大値は `256` です．

##  初期設定

テキストオブジェクト・スクリプト入力ボックス両方とも機能無効．

```ini
tabstops_text=-1
tabstops_script=-1
```

# `replace_tab_text`, `replace_tab_script`

[`TAB` 文字入力で指定の文字列を入力する機能](テキスト入力ボックス関連の機能#テキスト入力ボックスでの-tab-文字入力を別の文字列に置き換える機能)の設定ができます．

- 置き換えたい文字列を指定します．

  指定文字列はシングルクォート (`'`) やダブルクォート (`"`) で囲うのを推奨します．冒頭や末尾が空白文字（半角空白や `TAB` 文字を含む）の場合 `.ini` 形式の仕様で無視されるため必須です．

- `TAB` 文字 1 字だけの文字列を指定することで，この機能を無効化できます．
- エスケープ文字などの機能はないため，改行文字などの制御文字は一部（`TAB` や空白など）を除いて使用できません．
- 設定ファイルは UTF-8 形式で保存しないと文字化けする可能性があります．
- 文字数は UTF-8 で 256 バイトまでです．

##  初期設定

テキストオブジェクト・スクリプト入力ボックス両方とも機能無効．

```ini
replace_tab_text="	"
replace_tab_script="	"
```

