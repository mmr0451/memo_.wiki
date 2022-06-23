### 目次
1. [そもそも、HTMLとは？](#そもそも、HTMLとは？)
1. [HTML,CSS入門](#HTML,CSS入門)
1. [書くツール](#書くツール)
1. [HTMLをとりあえず書く](#HTMLをとりあえず書く)
1. [色を変えてみる](#色を変えてみる)
1. [フォントサイズ](#フォントサイズ)
1. [フォントの指定](#フォントの指定)
1. [フォントのウェイト](#フォントのウェイト)
1. [フォント候補について](#フォント候補について)
1. [優先度](#優先度)
1. [複数の要素を指定](#複数の要素を指定)
1. [リスト](#リスト)
1. [改行](#改行)
1. [背景色](#背景色)
1. [サイズ](#サイズ)
1. [動画](#動画)
1. [画像](#画像)
1. [縦並び](#縦並び)
1. [検証](#検証)
1. [classとid](#classとid)
1. [flexboxとfloat(未編集)](#flexboxとfloat)


<br>



***

### そもそも、HTMLとは？
[HTML: HyperText Markup Language](https://developer.mozilla.org/ja/docs/Web/HTML)
> HTML (HyperText Markup Language) はウェブのもっとも基本的な構成要素です。 HTML はウェブページの基本レイアウトに従ってウェブページのコンテンツを記述し定義するものです。 HTML に隣接する他の技術としては、ウェブページの表示や表現を記述するもの (CSS) または機能や振る舞いを記述するもの (JavaScript) があります。

<br>



***

### HTML,CSS入門

[ウェブ入門](https://developer.mozilla.org/ja/docs/Learn/Getting_started_with_the_web)
> ウェブ入門は、実用的なウェブ開発の入門シリーズです。まずはじめに、簡単なウェブページを作るのに必要なツールをセットアップします。そして、簡単なコードを書いたら、実際にウェブに公開します。

[mozilla CSS入門](https://developer.mozilla.org/ja/docs/Learn/CSS/First_steps/Getting_started)
> この記事では、かんたんな HTML コードに CSS を適用させ、その過程でこの言語についての実用的なことを学びます。

<br> 



***

### 書くツール

どれでもOK  
プラグイン入れたらなんとかなります。
* [Visual Studio Code](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
* [ATOM](https://atom.io/)
* [ADOBE DREAMWEAVER](https://www.adobe.com/jp/products/dreamweaver.html)
* その他

Visual Studio Codeは、この２つを入れれば多分OK  
<img width="284" alt="スクリーンショット 2021-09-01 14 38 45" src="https://user-images.githubusercontent.com/45248018/131618183-440f0855-f893-409b-bb9b-b49dbd15ac36.png">

<br>



***

### HTMLをとりあえず書く

```html
<html>
  <head>
  </head>
  <body>
      <h1>見出し１（H1）</h1>
  </body>
</html>
```

<img width="234" alt="スクリーンショット 2021-08-31 21 24 02" src="https://user-images.githubusercontent.com/45248018/131501959-d00bf460-fdd6-45b1-928c-b747d7bcb0ab.png">

[HTMLの見出し要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/Heading_Elements)
> HTMLの h1 ~ h6 要素は、セクションの見出しを6段階で表します。 h1 が最上位で、 h6 が最下位です。

<br>



***

### 色を変えてみる

```css
h1{
  color: blue;
}
```

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
      <h1>見出し１（H1）</h1>
  </body>
</html>
```

<img width="239" alt="スクリーンショット 2021-08-31 21 54 22" src="https://user-images.githubusercontent.com/45248018/131506808-ebb85c2e-a958-4269-b3f2-effcd4ba765b.png">

html headのなかにlinkを追加(cssの保存場所と名前を入れる)  
htmlとcssは、同じ場所に保存しています。  
<img width="318" alt="スクリーンショット 2021-08-31 21 57 53" src="https://user-images.githubusercontent.com/45248018/131506561-0d78d840-5b8a-458d-acba-178747286cbb.png">

[color](https://developer.mozilla.org/ja/docs/Web/CSS/color)
> CSS の color プロパティは、要素のテキストやテキスト装飾における前景色の色の値を設定し、 currentcolor の値を設定します。 currentcolor は他のプロパティの間接的な値として使用される可能性があり、 border-color のような他の色に関するプロパティの既定値にもなったりします。

[link　外部リソースへのリンク要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/link)
> HTML 外部リソースへのリンク要素 link は、現在の文書と外部のリソースとの関係を指定します。この要素はスタイルシートへのリンクに最もよく使用されますが、サイトのアイコン ("favicon" スタイルのアイコンと、モバイル端末のホーム画面やアプリのアイコンの両方) の確立や、その他のことにも使用されます。

<br>



***

### フォントサイズ

```css
h1{
  font-size: 30px;
}
```

<img width="222" alt="スクリーンショット 2021-08-31 22 36 16" src="https://user-images.githubusercontent.com/45248018/131512297-6857348f-7d71-47c5-ac12-986c43fdc0cc.png">

[font-size](https://developer.mozilla.org/ja/docs/Web/CSS/font-size)
> CSS の font-size プロパティはフォントの大きさを定義します。フォントの大きさを変更すると、フォントの大きさに相対的な <length> の単位例えば em, ex, なども更新されます。

<br>



***

### フォントの指定

```css
h1{
  font-family: "游明朝体";
}
```

<img width="227" alt="スクリーンショット 2021-08-31 22 48 20" src="https://user-images.githubusercontent.com/45248018/131514250-3a3fdfdc-c96f-4396-9652-eef069d0e7c7.png">

[font-family](https://developer.mozilla.org/ja/docs/Web/CSS/font-family)
> CSS の font-family プロパティは、選択した要素に対して、フォントファミリ名や総称ファミリ名の優先順位リストを指定することができます。

<br>



***

### フォントのウェイト

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <p>あいうえおかきくけこ</p>
  </body>
</html>
```

```css
p{
  font-weight:bold;
}
```

<img width="172" alt="スクリーンショット 2021-09-06 17 28 22" src="https://user-images.githubusercontent.com/45248018/132186608-f353cdf6-64b6-4b34-9170-c6bc4f08633d.png">

[p 段落要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/p)
> p テキストの段落を表します。視覚メディアにおいて、段落はふつう隣接するブロックと上下の空白や最初の行の字下げによって隔てられたテキストのブロックとして表現されますが、 HTML の段落は画像やフォーム欄などの関連するコンテンツを構造的にまとめることができます。

[font-weight](https://developer.mozilla.org/ja/docs/Web/CSS/font-weight)
> font-weight は CSS のプロパティで、フォントの太さ (あるいは重み) を指定します。実際に表示されるフォントの太さは、現在設定されている font-family に依存する場合があります。

<br>



***

### フォント候補について

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <p>あいうえおかきくけこ</p>
  </body>
</html>
```

  
```css
p{
  font-family: "游明朝体";
  font-family: "メイリオ";
  font-family: "MS ゴシック";
}
```

※もっと素直に書けるよ  
```css
p{
  font-family: "MS ゴシック","メイリオ","游明朝体";
}
```

MS ゴシックは、macにないので表示されない。  
メイリオは時代によるらしい(?)  
<img width="888" alt="スクリーンショット 2021-09-09 16 07 02" src="https://user-images.githubusercontent.com/45248018/132639490-17b87437-9932-452c-8024-690ad012359e.png">

[font-family](https://developer.mozilla.org/ja/docs/Web/CSS/font-family)
> font-family プロパティでは、優先順位の高い方から低い方へ、フォントのリストを指定します。フォント選択は、ユーザーのシステム上に存在する、リスト中の一番最初に指定されたフォントを選んで終わるとは限りません。むしろ、フォント選択は 1 文字ずつ行われます。なぜなら、利用可能なフォントが、その文字を表示するのに必要なグリフを欠いている場合には、そのフォントよりも順位の低い利用可能なフォントが試行されるからです (ただし、これは Internet Explorer 6 およびそれ以前では動作しません)。フォントが一部のスタイル、種類、大きさでのみ利用可能な場合、これらのプロパティがどのフォントファミリを選択するかに影響する可能性があります。

[メイリオ](https://www.morisawa.co.jp/culture/dictionary/1945)
> Windows Vista以降のシステム表示用に採用されたフォントで、フォントの名称は「明瞭」に由来します。 従来のMS UIゴシックよりも高い可読性を目標に作られました。

<br>



***

### 複数の要素を指定

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <p>あいうえおかきくけこ</p>
  </body>
</html>
```

```css
p{
  color: #008080;
  font-size: 40px;
  font-family: "游明朝体";
  font-weight:bold;
}
```

<img width="412" alt="スクリーンショット 2021-09-07 15 28 30" src="https://user-images.githubusercontent.com/45248018/132295457-15704af7-5bf6-413b-98ac-62df3b2d8e63.png">

<br>



***

### 優先度

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <p>あいうえおかきくけこ</p>
  </body>
</html>
```

```css
p{
  font-family: "游明朝体";
  font-family: "游ゴシック体";
}
```

cssは、下に書いたものが優先されるので  
游ゴシック体が表示されている
<br>
<img width="858" alt="スクリーンショット 2021-09-08 14 45 44" src="https://user-images.githubusercontent.com/45248018/132453476-ed305b43-735a-418e-894a-bf433e4db9b5.png">

<br>

游ゴシック体をOFFにしたので、游明朝体が表示されている  
<img width="822" alt="スクリーンショット 2021-09-08 14 54 27" src="https://user-images.githubusercontent.com/45248018/132455201-cf7a8d48-1a16-4518-92ab-10737fb1b3c4.png">

<br>

両方をOFFにしたので、os標準のフォントが表示される  
<img width="817" alt="スクリーンショット 2021-09-08 14 55 34" src="https://user-images.githubusercontent.com/45248018/132455527-506b150b-8c41-4dbb-83fa-97688fdd20cc.png">

[詳細度](https://developer.mozilla.org/ja/docs/Web/CSS/Specificity)
> 詳細度の計算方法
詳細度は CSS 宣言が適用される際の重みであり、一致するセレクターそれぞれの種類の数によって特定されます。複数の宣言が同じ詳細度であれば、 CSS の中で最後に宣言されたものが要素に適用されます。詳細度は同じ要素に対して複数の宣言が行われている場合のみ適用されます。 CSS の規則として、直接対象となった要素は要素が祖先から継承した規則よりも常に優先されます。

<br>



***

### リスト

cssは特に指定なし。

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <ul>
      <li>りんご</li>
      <li>みかん</li>
      <li>ぶどう</li>
    </ul>
  </body>
</html>
```

<img width="125" alt="スクリーンショット 2021-09-01 11 31 09" src="https://user-images.githubusercontent.com/45248018/131602214-8aae4a6d-7a2d-4c37-90f4-5a22c26f00e4.png">

[html list](https://developer.mozilla.org/ja/docs/Web/HTML/Element/li)
> リストの項目を表すために用いられます。

<br>

頭についている丸を消すとき(必要になることがあるのか不明ですが)
<br>
※htmlは同じで、cssに追加。
```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <ul>
      <li>りんご</li>
      <li>みかん</li>
      <li>ぶどう</li>
    </ul>
  </body>
</html>
```

css

```css
ul {
	list-style: none;
  }

```

<img width="110" alt="スクリーンショット 2022-03-28 22 22 31" src="https://user-images.githubusercontent.com/45248018/160407177-9b1ca648-bb1e-401b-acb7-4e0405f162e7.png">

[list-style](https://developer.mozilla.org/ja/docs/Web/CSS/list-style)
> list-style は CSS の一括指定プロパティで、リストのすべてのスタイルプロパティを設定します。

<br>


***

### 改行

cssは特に指定なし。

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <p>
      改行文改行文改行文改行文改行文改行文
      <br>
      改行文改行文改行文改行文改行文改行文
    </p>
  </body>
</html>
```

<img width="305" alt="スクリーンショット 2021-09-01 11 40 15" src="https://user-images.githubusercontent.com/45248018/131602996-5de35678-fb49-4997-b537-8cee8c662a13.png">

[br　改行要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/br)
> br　要素 は、文中に改行（キャリッジリターン）を生成します。詩や住所など、行の分割が重要な場合に有用です。

<br>



***

### 背景色

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <div class="test-area">
      <p>あいうえおかきくけこ</p>
    </div>
  </body>
</html>
```

```css
.test-area{
  background-color: #74992e;
}

```

<img width="496" alt="スクリーンショット 2021-09-01 15 14 56" src="https://user-images.githubusercontent.com/45248018/131621224-114c480e-432c-468a-bf90-1705469013b6.png">

[class](https://developer.mozilla.org/ja/docs/Web/HTML/Global_attributes/class)
> class グローバル属性 は、要素のクラスを空白区切りで並べたリストで、大文字小文字を区別します。クラスは CSS の クラスセレクター や JavaScript の DOM メソッド document.getElementsByClassName といった関数により、特定の要素を選択したり特定の要素にアクセスしたりすることを可能にします。

[div コンテンツ区分要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/div)
> HTML の コンテンツ区分要素 div は、フローコンテンツの汎用コンテナーです。 CSS を用いて何らかのスタイル付けがされる (例えば、スタイルが直接適用されたり、親要素にフレックスボックスなどの何らかのレイアウトモデルが適用されるなど) までは、コンテンツやレイアウトには影響を与えません。

[background-color](https://developer.mozilla.org/ja/docs/Web/CSS/background-color)
> CSS の background-color プロパティは、要素の背景色を設定します。

<br>



***

### サイズ

htmlは以下のまま。

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <div class="test-area">
      <p>あいうえおかきくけこ</p>
    </div>
  </body>
</html>
```

```css
.test-area{
  height: 150px;
  width: 200px;
  background-color: #74992e;
}
```

<img width="205" alt="スクリーンショット 2021-09-01 16 25 02" src="https://user-images.githubusercontent.com/45248018/131631102-c9141b23-7304-4009-a48f-96b4ee81a809.png">

[CSS によるサイズ設定](https://developer.mozilla.org/ja/docs/Learn/CSS/Building_blocks/Sizing_items_in_CSS)
> これまでのさまざまなレッスンで、CSS を使用してウェブページ上のアイテムのサイズを調整するいくつかの方法に出会いました。デザイン作業をしていくうえで、それぞれの手法がどれほど大事かを理解することが重要です。このレッスンでは、CSS によって要素のサイズを設定する方法をまとめ、サイジングに役立ついくつかの用語を定義します。

<br>



***

### 動画

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <video controls width="480">
      <source src="sample_mp4.mp4" type="video/mp4">
  </video>  
  </body>
</html>
```

※これは画像  
<img width="490" alt="スクリーンショット 2021-09-06 11 27 31" src="https://user-images.githubusercontent.com/45248018/132153016-168194e9-0168-4920-a789-aa75e5d6db06.png">  

html,css,mp4を同じ階層に入れているので、パスは単純になる。  
source src="sample_mp4.mp4"  
<img width="412" alt="スクリーンショット 2021-09-06 11 46 08" src="https://user-images.githubusercontent.com/45248018/132153425-e70e0f11-84c4-4b42-9eeb-403cd9ba48f1.png">


[video 動画埋め込み要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/video)
> HTML の映像要素 video は、文書中に映像再生に対応するメディアプレイヤーを埋め込みます。 video を音声コンテンツのために使用することもできますが、 audio 要素の方がユーザーに取って使い勝手が良いかもしれません。

<br>



***

### 画像

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <img src="sample_a.png">
    <img src="sample_b.png">
  </body>
</html>
```

横に並べるだけなら、とくに何も書かなくてOK  
(レスポンシブにする場合は別)  
<img width="1040" alt="スクリーンショット 2021-09-06 13 24 57" src="https://user-images.githubusercontent.com/45248018/132160459-8c898f20-5e98-48bb-bd6b-8b4d652c1d57.png">

pngも同じ階層に入れているので、パスは単純になる。  
src="sample_b.png"  
<img width="413" alt="スクリーンショット 2021-09-06 13 28 59" src="https://user-images.githubusercontent.com/45248018/132160742-0f46690f-bedd-4e6f-a097-cfb40c597acc.png">

[HTML の画像](https://developer.mozilla.org/ja/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
> 単に画像を Web ページに配置するには、img 要素を使用します。これは有用であるために少なくとも1つの属性 — src (フルタイトルやソースと呼ばれることもあります) を必要とする 空要素 (テキストコンテンツまたは終了タグがないことを意味する) です。src 属性には、a 要素の href 属性値と同じように、ページに埋め込む画像を指すパスが含まれ、相対 URL または絶対 URL にすることができます。

<br>



***

### 縦並び

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <div class="image_set">
      <div>
        <img src="sample_a.png">
      </div>
      <div>
        <img src="sample_b.png">
      </div>
  </div>
  </body>
</html>
```


```css
.image_set{
  flex-direction: column;
}
```

2つ目の画像が切れていますが、縦に並んでいます。  
<img width="518" alt="スクリーンショット 2021-09-06 15 30 02" src="https://user-images.githubusercontent.com/45248018/132170733-7d83c6f0-5035-4bdf-9239-6f3c62de611b.png">  

[flex-direction](https://developer.mozilla.org/ja/docs/Web/CSS/flex-direction)
> flex-direction は CSS のプロパティで、主軸の方向や向き (通常または逆方向) を定義することにより、フレックスコンテナー内でフレックスアイテムを配置する方法を設定します。


　最近だとflexboxで、　ちょっと前だとfloatらしい  
[フレックスボックスの基本概念](https://developer.mozilla.org/ja/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox)
> 通常フレックスボックスと呼ばれている Flexible Box Module は一次元のレイアウトモデルとして、またインターフェイス中のアイテム間でスペースの分配をする機能と強力な位置合わせをする機能を提供するものとして設計されました。この記事ではフレックスボックスの主な特徴の概要を示します。詳細については、このガイドのほかのページで説明します。
フレックスボックスが一次元であることは、フレックスボックスが一つの次元、つまり行か列のいずれかの方向にしかレイアウトしないことを述べています。これは CSS グリッドレイアウトが行と列の二次元を同時に制御するモデルであることと対照的です。

<br>



***

### 検証

html cssは、[フォントのウェイト](#フォントのウェイト)の内容と同じ

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <p>あいうえおかきくけこ</p>
  </body>
</html>
```

```css
p{
  font-weight:bold;
}
```

<br>

chromeで右クリック、検証を押す  
<img width="394" alt="スクリーンショット 2021-09-06 17 47 46" src="https://user-images.githubusercontent.com/45248018/132189052-0ae4f49a-a2fd-461d-bb38-ac073bc62026.png">

<br>
<br>

難しそうな画面が出てきますが、大丈夫です  
<img width="1227" alt="スクリーンショット 2021-09-06 17 48 26" src="https://user-images.githubusercontent.com/45248018/132189280-2762f65d-9d85-423e-bcdf-882e6a8cb83c.png">

<br>
<br>

確認したい場所を選びます  
<img width="871" alt="スクリーンショット 2021-09-06 17 49 36" src="https://user-images.githubusercontent.com/45248018/132189554-be94f1e9-6e87-47cd-ada6-1e2e39fd4ef3.png">

<br>
<br>

cssで設定したものが見れます  
<img width="727" alt="スクリーンショット 2021-09-06 17 40 41" src="https://user-images.githubusercontent.com/45248018/132189754-bec6f464-9bcc-4c86-8879-adf108a75663.png">

<br>
<br>

on offで確認可能  
<img width="706" alt="スクリーンショット 2021-09-06 17 41 26" src="https://user-images.githubusercontent.com/45248018/132189904-2b042291-8535-4676-873f-393afd701234.png">

<br>
<br>

編集すると、反映されます。　
<br>
しかし、保存はされないので(リロードすれば戻る)。
<br>
自由にいろいろ試してみましょう。


<br>



***

### classとid

[class](https://developer.mozilla.org/ja/docs/Web/HTML/Global_attributes/class)
> class グローバル属性 は、要素のクラスを空白区切りで並べたリストで、大文字小文字を区別します。クラスは CSS の クラスセレクター や JavaScript の DOM メソッド document.getElementsByClassName といった関数により、特定の要素を選択したり特定の要素にアクセスしたりすることを可能にします。

[id](https://developer.mozilla.org/ja/docs/Web/HTML/Global_attributes/id)
> id グローバル属性は、文書全体で一意でなければならない識別子 (ID) を定義します。この属性の用途は、リンク (フラグメント識別子を使用)、スクリプト、スタイル (CSS を使用) で要素を特定することです。

<br>



***