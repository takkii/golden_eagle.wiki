<div align="right">
    英語 (<a href="https://github.com/takkii/golden_eagle/wiki/manual">原文</a>) / 日本語 / 日本語 (<a href="https://github.com/takkii/golden_eagle/blob/main/wiki/manual_ja.md">HEAD</a>)
    <p> ※ 英文を加筆し、日本語化しました。</p>
</div>

### イヌワシ

- [x] 顔認識システムを細分化しました。

- [x] レッドアイズブラックドラゴンのストラップをジオラマ風に画像加工しREADME.mdに表示しました。

※ 次の更新で、[PyPi](https://pypi.org/project/golden-eagle/)側READMEレイアウトが崩れます、原因は画像を読めないためです。

#### 実装済み

- [x] GitHub公開。リリース版。

- [x] GitHub Actions、CIで検証済みです。但し、このライブラリを入れて依存解消すると8分くらいかかります。

※ GitHub Freeプラン、無料は2000分までの制限があります。この顔認証システムを利用したCIは、250回/月が目安です。

- [x] 1対多の顔認識のためのデータ分析ファイルを作成しました。([analyze.py](https://github.com/takkii/golden_eagle/blob/main/analyze.py))

- [x] analyzeフォルダ内、顔認識データ分析用ファイル構成にしました。

※ pypiパッケージとバージョンの相違があります。

- [x] プロジェクト内のファイルを実行できるように修正しました。

- [x] 緑色の線が表示されるようにしました。

- [x] 精度評価がfalseのとき、独自例外を発生するライブラリです。短絡ライブラリの顔認識版という位置づけです。

- [x] security.pyを移植、ライブラリ(main.py)から時間設定が出来ます。([security_ga.py](https://github.com/takkii/golden_eagle/blob/main/security_ga.py))

※ 指定を秒・分・日に変更するときなど、指定箇所を外部ファイル([security.py](https://github.com/takkii/golden_eagle/blob/main/security.py#L31))を変更し起動してください。

- [x] recognition.pyを移植、ライブラリ(main.py)から指定した2人分のリアルタイム顔認識を起動できます。([recognition_ga.py](https://github.com/takkii/golden_eagle/blob/main/recognition_ga.py))

※ 2人分以上のリアルタイム顔認識には、外部ファイル([recognition.py](https://github.com/takkii/golden_eagle/blob/main/recognition.py#L64))に追加し起動してください。

#### 更新履歴: 2026/01/26🆙

- [x] 日本語を加筆し編集をしました。

#### 始めに

```markdown
精度が低いほど同一人物である可能性が高くなります。
```

> 私自身が20代～40代前半の就職活動で使った履歴書写真をもとに顔写真を比較してみました。 

> 精度が0.31以下に保つように比較します。同じ条件の顔写真でも別人として認識されてしまうことがわかりました。

※ ただし、これは私の個人的な意見です。

#### v1.0.0

> facecompare: v1.0.4

> golden-eagle: v1.0.0

- 上記パッケージは、名前のリファクタリング以外同じです。

※ facecompareの上記バージョンは、GitHubでパッケージを公開中です。

#### v1.0.1

- [x] READMEを更新し、メッセージを変更しました。

- [x] 解消する依存ライブラリを、requirements.txtに追加しました。

※ 大きな変更は以上です。

#### v1.0.2

~~この画像は本人です。(v1.0.0 ~ v1.0.1)~~

> 顔認識比較後の出力メッセージの内容を変更しました。

※ メッセージによる混乱を避けるため⭕️❎️に変更しました。

#### v1.0.3

```markdown
使用する顔検出モデル。
「hog」は精度は劣りますが、CPU では高速です。
「cnn」はより正確なディープラーニングモデルであり、
GPU/CUDA アクセラレーション (利用可能な場合)。
初期値は「hog」です。
```

```python
...
# 初期値は「hog」です。
lo_before = face_recognition.face_locations(my_before, model='cnn')
lo_after = face_recognition.face_locations(my_after, model='cnn')
...
```

[face-recognition ドキュメント](https://face-recognition.readthedocs.io/en/latest/face_recognition.html)

#### 変更履歴: 2025年七夕, v1.0.4

> 内包している機能を分離しました。

#### v1.0.5 ~ v1.0.5.1

- 精度評価: 精度が 0.32 より大きい場合は例外がスローされます。

- デバッグ出力、⭕️❎️ が削除されました。

- インストール中に依存するライブラリを解決します。

- 内部構造がリファクタリングされました。

> 動作しない場合は、Pythonコードを自分で修正してください。

※ WSL2でユーザテスト済み、run.py。(確認したバージョン: v1.0.0 ~ v1.0.5.1)

#### v1.0.5.1

```markdown
例えば、ユニットテストやGitHub Actionsなどに使用できます。
用途、現在作業している人物が同一人物であるかどうかを確認するためなどに使います。
```

#### v1.0.5.2

- [x] このライブラリをinstallする時に解消するライブラリを減らしました。

- [x] ~/golden_eagle_log/ にログを作成するようになりました。

- [x] ユニットテストを意識しました。ただ、ビルドする分数は変わらないと思います。

※ README、CIテストバッジを設置しましたがプライベートレポジトリなので私以外見れません。

#### v1.0.5.3 (しばらくそのままかずっとそのまま)

- [x] 精度評価を設定できるようにしました。

- [x] compare_before_afterの第三引数にfloat型の浮動小数点数を入れます。

- [x] '~/golden_eagle/d.log'とログファイルを出力するようにしました。

➙ golden_eagleフォルダがなければホームディレクトリに作成してください。

※ このライブラリは設定ファイルになりました。通常、使用者が数値をセットしてください。

#### v1.0.5.4 (定期メンテナンス)🔄

- Black Formatter(vscode)、Pythonのコードフォーマットを各ファイルに適用しました。

- README.md、GitHubActionバッジのリンク削除。メッセージを調整しました。(cp932対策)

> UnicodeDecodeError: 'cp932' codec can't decode byte 0x9e in position 361: illegal multibyte sequence

- ＊依存ライブラリ、Python3.14.0に対応していないことを確認。

```markdown
# opencv-pythonの依存ライブラリ
numpy 2.2.6 # opencv-python依存でインストール
numpy 2.3.3 # 最新、python3.14.0に対応
```

※ 依存するnumpyが最新ではないため、Python3.13.8を使ってください。

今後も、定期的にメンテナンスします。

#### v1.0.5.5 デザイン変更🎨

- 線の色、ピンク → グリーンに変更しました。

- 線の太さ、2 → 3に数字を上げました。

- GitHubで公開しました。[公開先](https://github.com/takkii/golden_eagle)。

※ 顔認識後の線を見やすくするための変更です。

#### v1.0.5.6

- Python3のバージョンにより緑色の線が表示されなくなりました。

- それにともない内部をリファクタリングしました。

- analyze.py、1対多の顔認識のためのデータ分析ファイルです。

※ 全く同じ画像のとき、0.になります。

#### v1.0.5.7

- 緑色の線が表示するようにしました。ユーザテスト済です。

- golden-eagle、短絡ライブラリの顔認識版の位置づけにしました。

- リファクタリング、ファイル名などを調整しました。

- analyze.py、比較先比較元の顔写真を起動するようにしました。

※ その他、諸々の調整をしました。

#### v1.0.5.8 ~ v1.0.5.8.1

- ニュアンスを変え、メッセージの変更をしました。

- README.mdのURLリンクを変更しました。

- リファクタリングを進行しました。

※ 定期メンテナンスです。

#### v1.0.5.9 ~ 

<s> JetBrains、PyCharm Community Editionに移行しました。</s>

JetBrains、Clionの非商用ライセンスに移行しました。

※ PyCharmのライセンスが変更されて非商用ライセンスが提供されないため。

#### v1.0.5.10

- security.pyを移植後、外部ファイルを作成しました。([security_ga.py](https://github.com/takkii/golden_eagle/blob/main/security_ga.py))

※ 防犯カメラ機能、起動前に時間設定が出来ます。

#### v1.0.6

- recognition.pyを移植後、外部ファイルを作成しました。([recognition_ga.py](https://github.com/takkii/golden_eagle/blob/main/recognition_ga.py))

※ 指定した2人分のリアルタイム顔写真がライブラリから起動できます。


#### v1.0.6.1

- [main.py](https://github.com/takkii/golden_eagle/blob/main/golden_eagle/main.py#L160)/[recognition.py](https://github.com/takkii/golden_eagle/blob/main/recognition.py#L60)、内部/外部カメラの読み込みを同時から切り分けました。

※ 同じ値を読まないので、個別でカメラを設定出来ます。

#### 環境構築

```markdown
# pypiからインストールします
pip3 install golden-eagle

# ホームディレクトリに移動
cd $HOME

# ダウンロード
curl --output requirements.txt https://raw.githubusercontent.com/takkii/facecompare/refs/heads/main/requirements.txt

# 依存ライブラリ解消
pip3 install -r requirements.txt

# 不要なので削除してください
rm -rf requirements.txt
```

> pypiパッケージを使用していて動作しない場合は、

※ requirements.txt 内の依存ライブラリを解決してみてください。

#### WSL2 / RockyLinux 公式版 10 (例)

```markdown
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in 
"/home/username/.anyenv/envs/pyenv/versions/3.13.5/lib/python3.13/site-packages/cv2/qt/plugins" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: xcb.

[1]    1662 IOT instruction (core dumped)  python run.py
```

> sudo dnf install qt5-devel

※ 上記コマンドを実行してみてください。opencv-pythonはqt5に依存しているようです。

```markdown
# エラーメッセージ上の方にあるかも
qt.qpa.xcb: could not connect to display
```

```markdown
# ~/.zshrcに追加
export DISPLAY=:0.0
```

```markdown
# .wslconfigから削除
guiApplications=false
```

```markdown
# wslを再起動
wsl --shutdown
```

※ GUIアプリケーションをWSL2で実行できないとき、私の環境では上記コマンドで起動しました。