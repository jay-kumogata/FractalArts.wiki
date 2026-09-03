## フラクタル芸術作品（2026年編）

### 2026-02-13

昨年，アイザワアトラクタを描いて，3次元のストレンジアトラクタは，ほぼコンプリートになりました．
アイザワアトラクトの「アイザワ」の由来は，定説がなく，早稲田大学の相澤洋二先生の名にちなむ説が有力らしいです．

### 2026-03-13

去年，大阪万博に行った時に，GrayScottモデルのミャクミャクバージョンを作りました．
[ここ](https://kitao.github.io/pyxel/wasm/launcher/?run=jay-kumogata.FractalArts.pyxel.grayscott.grayscott&packages=numpy)から，動かせます．

![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/grayscott/screenshots/grayscott_wanderingbubbules11.gif)

### 2026-04-11

晩春の頃に，「ストレンジアトラクタ」の一種である「シモーヌ・アトラクタ」を，Pyxel/Pythonで描きました．
Githubの方には，ソースコードを公開しましたが，Xには投稿していませんでした．
[リンク](https://kitao.github.io/pyxel/wasm/launcher/?run=jay-kumogata.FractalArts.pyxel.simone.simone&packages=numpy)から，ブラウザでも動かせます．

![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/simone/screenshots/simone01.gif)
![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/simone/screenshots/simone02.gif)
![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/simone/screenshots/simone03.gif)

シモーヌアトラクタの常微分方程式は，以下で示されます．

$x_{n+1}=sin(x_{n}^2 - y_{n}^2 + a)$<br>
$y_{n+1}=cos(2x_{n} y_{n} + b)$<br>
$where \ a \ and \ b \ are \ constants.$<br>

パラメータとしては，a = 0.54, b = 1.21，初期条件としては，x = 0.0，y = 0.0，z = 0.0 を与えています．

### 2026-04-18

「[Pythonで正１２面体描画](https://note.com/xenonex_88/n/n281b735737da)」という記事を見つけたので，Pyxelで表示させてみました．
正十二面体が回転するだけです．
[ここ](https://kitao.github.io/pyxel/wasm/launcher/?run=jay-kumogata.FractalArts.pyxel.dodeca.dodeca&packages=numpy)から動かせます．

![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/dodeca/screenshots/dodeca01.gif)
![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/dodeca/screenshots/dodeca02.gif)

### 2026-05-31

フラクタル芸術の[作品リスト](https://github.com/jay-kumogata/FractalArts)を整理しました．
①セルオートマトン(Cellular Automaton)，②フラクタル(Fractal)，③ストレンジアトラクタ(Strange Attractor)，④その他(Miscellaneous)の4種類に分類しました．

### 2026-09-02

球体が回転するだけです．
[ここ](https://kitao.github.io/pyxel/wasm/launcher/?run=jay-kumogata.FractalArts.pyxel.sphere.sphere&packages=numpy)から動かせます．

![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/sphere/screenshots/sphere01.gif)
![](https://github.com/jay-kumogata/FractalArts/blob/main/pyxel/sphere/screenshots/sphere02.gif)

以上