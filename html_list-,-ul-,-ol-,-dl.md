### 目次
1. [環境 CODEPEN](#環境CODEPEN)
1. [ul,ol,dlの違い](#uloldlの違い)
1. [ul](#ul)
1. [ol](#ol)
1. [dl](#dl)
1. [list-style-type](#list-style-type)
1. [ドットを消す](#ドットを消す)


<br>

***

### 環境 CODEPEN

実行結果がすぐわかるので。おすすめです。

[CODEPEN](https://codepen.io/)
> The best place to build, test, and discover front-end code.
CodePen is a social development environment for front-end designers and developers. Build and deploy a website, show off your work, build test cases to learn and debug, and find inspiration.


<img width="552" alt="スクリーンショット 2022-03-29 15 18 30" src="https://user-images.githubusercontent.com/45248018/160546039-bf0600cd-d5a8-46a7-9f23-fc7917ba02ec.png">



<br>

***

### ul,ol,dlの違い

[ul: 順序なしリスト要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/ul)
> HTMLの ul 要素は、項目の順序なしリストを表します。一般的に、行頭記号を伴うリストとして描画されます。


[ol: 順序付きリスト要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/ol)
> HTMLの ol 要素は、項目の順序付きリストを表します。ふつうは番号付きのリストとして表示されます。

[dl: 説明リスト要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/dl)
> HTML の dl 要素は、説明リストを表します。この要素は、一連の用語 ( dt 要素を使用して指定) と説明 ( dd 要素によって提供) をリスト化したものです。一般的な使用例として、用語集の作成やメタデータ (キーと値のペアのリスト) の表示が挙げられます。


***

### ul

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

ー  
結果

<img width="125" alt="スクリーンショット 2021-09-01 11 31 09" src="https://user-images.githubusercontent.com/45248018/131602214-8aae4a6d-7a2d-4c37-90f4-5a22c26f00e4.png">

ー  

[html list](https://developer.mozilla.org/ja/docs/Web/HTML/Element/li)
> リストの項目を表すために用いられます。

<br>


***



### ol

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <ol>
      <li>ねこ</li>
      <li>いぬ</li>
      <li>とり</li>
      <li>りす</li>
    </ol>
  </body>
</html>
```

ー  
結果

<img width="130" alt="スクリーンショット 2022-03-29 11 30 28" src="https://user-images.githubusercontent.com/45248018/160521694-6d7bcc5f-77b5-4cb0-bc3b-0234d3c258c1.png">

ー  

[ol:順序付きリスト要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/ol)
> HTML の ol 要素は、項目の順序付きリストを表します。ふつうは番号付きのリストとして表示されます。


***


### dl

```html
<html>
  <head>
    <link rel="stylesheet" href="dec.css">
  </head>
  <body>
    <dl>
      <dt>大きな森</dt>
      <dd>小さい動物</dd>

      <dt>大きな湖</dt>
      <dd>小さな水草</dd>
    </dl>
  </body>
</html>
```

ー  
結果
  
<img width="146" alt="スクリーンショット 2022-03-29 14 37 47" src="https://user-images.githubusercontent.com/45248018/160540845-4db55a3e-59f7-4ee7-9beb-a8e3d002c07c.png">

ー  

[dl: 説明リスト要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/dl)
> HTML の dl 要素は、説明リストを表します。この要素は、一連の用語 ( dt 要素を使用して指定) と説明 ( dd 要素によって提供) をリスト化したものです。一般的な使用例として、用語集の作成やメタデータ (キーと値のペアのリスト) の表示が挙げられます。

<br>

***

### list-style-type

他のスタイルにしたいとき  
(調べると色々あります)   


「A」から「Z」
```html

<html>
  <body>
    <ol style="list-style-type: upper-alpha;">
        <li>ねこ</li>
        <li>いぬ</li>
        <li>とり</li>
        <li>りす</li>
      </ol>
  </body>
</html>

```

ー  
結果  

<img width="74" alt="スクリーンショット 2022-04-14 6 49 11" src="https://user-images.githubusercontent.com/45248018/163276159-a95f2ac5-2307-4ea0-a1ce-218201db1b5e.png">

ー  

「あ」から「ん」
```html

<html>
  <body>
    <ol style="list-style-type:hiragana;">
        <li>ねこ</li>
        <li>いぬ</li>
        <li>とり</li>
        <li>りす</li>
      </ol>
  </body>
</html>

```

ー  

結果  

<img width="80" alt="スクリーンショット 2022-04-14 6 50 58" src="https://user-images.githubusercontent.com/45248018/163276385-82d1d603-4956-4531-90cf-c41259dcae57.png">

ー  

[list-style-type](https://developer.mozilla.org/ja/docs/Web/CSS/list-style-type)
> list-style-type は CSS のプロパティで、リスト項目要素のマーカーを設定します (円、文字、独自のカウンタースタイルなど)。


***

### ドットを消す
(必要になることがあるのか不明ですが)

<br>

※htmlは上の[ul](#ul)と同じで、cssに内容を追加。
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

ー  
結果  
<img width="110" alt="スクリーンショット 2022-03-28 22 22 31" src="https://user-images.githubusercontent.com/45248018/160407177-9b1ca648-bb1e-401b-acb7-4e0405f162e7.png">

ー  

[list-style](https://developer.mozilla.org/ja/docs/Web/CSS/list-style)
> list-style は CSS の一括指定プロパティで、リストのすべてのスタイルプロパティを設定します。

<br>


