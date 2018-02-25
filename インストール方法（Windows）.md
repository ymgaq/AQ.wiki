このページではWindowsユーザー向けにAQをGoGui上で動かす手順を解説します。

## 1. GoGuiのダウンロード
GoGuiはフリーの囲碁対局のためのGUIソフトウェアです。単体では思考する機能はないので、AQなどのいわゆる「思考エンジン」と呼ばれるソフトと連携することで、対局できるようになります。なお、GoGuiを動かすには[javaランタイム](https://www.java.com/ja/download/)が必要ですので、予めインストールしておいて下さい。  

すでにGoGuiをお持ちの方は`2. AQのダウンロード`に進んで下さい。  

まず[こちらのページ](https://sourceforge.net/projects/gogui/files/gogui/1.4.9/)から`gogui-1.4.9-install.exe`をダウンロードします。ダウンロードできたらダブルクリックするとインストールが開始しします。

![install](https://user-images.githubusercontent.com/32036527/36631628-e318f2cc-19be-11e8-9113-e69b04dfaa8d.PNG)

基本的に`next`や`I agree`を選択すればOKです。  
デスクトップに生成されたショートカットをダブルクリックするとGoGuiが起動します。  

![gogui](https://user-images.githubusercontent.com/32036527/36631659-7758e46a-19bf-11e8-9389-9cc4516565d9.PNG)

## 2. AQのダウンロード
[Release](https://github.com/ymgaq/AQ/releases)ページから最新版のファイルをダウンロードしてください。  

- nVidia製グラフィックボードがあるPCの場合・・・`AQ_win.zip`をダウンロード  
- グラフィックボードが無い or よくわからない・・・`AQ_mini_win.zip`をダウンロード
  
ダウンロードしたら解凍してできたフォルダ`AQ`または`AQ-mini`を好きな場所（例えば`C:\Users\user\AQ`など）に移動させて下さい。

（注）AQ_winはグラフィックボードで高速に演算できるのでプロ級の実力を発揮しますが、AQ_mini_winはCPUのみで計算するため大変弱く、アマチュア２～３段程度です。もし強いソフトをお望みであればnVidia製グラフィックボードを備えたPC（いわゆる[ゲーミングPC](http://kakaku.com/pc/gaming-pc/)）を購入することを検討してみて下さい。  

## 3. GoGuiにプログラムを登録する
GoGuiを起動させて、メニューの`プログラム`から`新規プログラム`を選択します。

![edit_pg0](https://user-images.githubusercontent.com/32036527/36631816-9e6dff66-19c1-11e8-801a-e58426027269.PNG)

コマンドに`2.`で解凍したフォルダの中にある`AQ.exe`を指定します。
`OK`を押して登録完了です。

![edit_pg1](https://user-images.githubusercontent.com/32036527/36631892-9a00ab4e-19c2-11e8-8486-18f664bc27b9.PNG)

AQを起動するには、`プログラム`->`プログラムの起動`から`AQ`を選択します。

![edit_pg2](https://user-images.githubusercontent.com/32036527/36631898-b0bf69c4-19c2-11e8-9d08-35937a143bf3.PNG)

起動に数分掛かる場合があり、「プログラムが応答していません」というメッセージが表示されることがありますが、「待機」を何回か押して待ってみて下さい。
プログラムが起動したら`ツール`->`GTPシェル`からAQのログをみることができます。

![edit_pg3](https://user-images.githubusercontent.com/32036527/36631939-2793a02e-19c3-11e8-9f9d-da5852419c68.PNG)

以上でプログラムの登録は完了です。

## 4. 対局する
`プログラム`->`プログラムの起動`から`AQ`を選択し、AQを起動させます。  
自分が黒で対局する場合は、盤面に石を置くと対局が開始します。  
また、AQに黒を打たせる場合はツールバーの「AQに黒を打たせる」を押すと、思考を開始します。  

![edit_pg4](https://user-images.githubusercontent.com/32036527/36631967-89b89246-19c3-11e8-80cc-bb7cb81c5254.PNG)

AQの思考設定は、AQ.exeがあるフォルダにある`aq_config.txt`を編集してください。  
次回以降の起動時に有効となります。

- `main time[sec]` AQの持ち時間（秒）
- `byoyomi[sec]` AQの秒読み時間（秒）

- `japanese rule` 日本ルールにしたい場合は`on`に設定して下さい（offの場合は中国ルール）
- `komi` コミ6目半にしたい場合は`komi =6.5`に変更して下さい。

例えば 日本ルール：持ち時間10分＋切れたら一手30秒で打たせたい場合は、次のように設定して下さい。

```
-main time[sec] =600
-byoyomi[sec] =30

-japanese rule =on
-komi =6.5
```

![edit_pg5](https://user-images.githubusercontent.com/32036527/36631986-c3ca1e32-19c3-11e8-82cc-c68eb54dd6be.PNG)

インストールの解説は以上です。