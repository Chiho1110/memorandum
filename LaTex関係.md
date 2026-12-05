# LaTex関係
## 目次
1.  [LaTexのインストール2023年版](#1)
2.  [LaTexでローマ数字を書きたい](#2)

<a id="1"></a>
## LaTexのインストール2023年版。

EPSファイルの形式の図を入れるためには、2023年版がよいらしい。
そうでなければ最新版や安定版をおすすめする。

1. TeX LiveのCDイメージのダウンロード
   https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/2023/ をブラウザで開き、texlive2023-20230313.iso をダウンロード。
2. CDイメージのマウント
  ダウンロードしてきたtexlive2023-20230313.isoをダブルクリックすると、仮想ドライブにマウントされる。
3. インストールスクリプトの実行：
  マウントされたCDの中にある、install-tl-windows.batをダブルクリックして、実行。
4. インストール

<a id="2"></a>
## LaTexでローマ数字を書きたい。

以下は、アルファベットを使って無理やり書く方法。

特にインポートとかは必要ない。
|ローマ数字|LaTexコード|
| --- | --- |
|Ⅰ|I (アルファベットのI)|
|Ⅱ|I\hspace{-1.2pt}I|
|Ⅲ|I\hspace{-1.2pt}I\hspace{-1.2pt}I|
|Ⅳ|I\hspace{-1.2pt}V
|Ⅴ|V (アルファベットのV)|
|Ⅵ|V\hspace{-1.2pt}I|
|Ⅶ|V\hspace{-1.2pt}I\hspace{-1.2pt}I|
|Ⅷ|V\hspace{-1.2pt}I\hspace{-1.2pt}I \hspace{-1.2pt} I|
|Ⅸ|I\hspace{-1.2pt}X|
|Ⅹ|X (アルファベットのX)|
