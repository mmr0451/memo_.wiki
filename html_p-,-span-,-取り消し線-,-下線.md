### 目次
1. [p](#p)
1. [span](#span)
1. [取り消し線](#取り消し線)
1. [下線](#下線)
1. [削除済み文字列要素](#削除済み文字列要素)
1. [ins](#ins)


<br>

***

### p

```html

<html>
  <body>
    <p>おはよう</p>
  </body>
</html>

```

ー  
結果

<img width="69" alt="スクリーンショット 2022-04-14 7 18 21" src="https://user-images.githubusercontent.com/45248018/163279451-9253e3af-b71f-4f91-839f-5bdb52bef5b1.png">

ー  



[p: 段落要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/p)
> HTML の p 要素は、テキストの段落を表します。視覚メディアにおいて、段落はふつう隣接するブロックと上下の空白や最初の行の字下げによって隔てられたテキストのブロックとして表現されますが、 HTML の段落は画像やフォーム欄などの関連するコンテンツを構造的にまとめることができます。




***

### span


```html
<html>
  <body>
    <p>おはようございます。<span class="text_red">いいお天気ですね。</span></p>
  </body>
</html>
```

```css
.text_red {
color:red;
}
```

ー  
結果

<img width="301" alt="スクリーンショット 2022-04-14 7 43 54" src="https://user-images.githubusercontent.com/45248018/163281938-aa99b6b4-a38e-4812-b680-7213ba32124a.png">

ー  

[span](https://developer.mozilla.org/ja/docs/Web/HTML/Element/span)
> HTML の span 要素は、記述コンテンツの汎用的な行内コンテナーであり、何かを表すものではありません。スタイル付けのため (class または id 属性を使用して)、または lang のような属性値を共有したりするために要素をグループ化する用途で使用することができます。他に適切な意味的要素がない時にのみ使用してください。 span は div 要素ととても似ていますが、 div がブロックレベル要素であるのに対し、 span はインライン要素です。

[class](https://developer.mozilla.org/ja/docs/Web/HTML/Global_attributes/class)
> class グローバル属性 は、要素のクラスを空白区切りで並べたリストで、大文字小文字を区別します。クラスは CSS の クラスセレクター や JavaScript の DOM メソッド document.getElementsByClassName といった関数により、特定の要素を選択したり特定の要素にアクセスしたりすることを可能にします。

[color](https://developer.mozilla.org/ja/docs/Web/CSS/color)
> CSS の color プロパティは、要素のテキストやテキスト装飾における前景色の色の値を設定し、 currentcolor の値を設定します。currentcolor は他のプロパティの間接的な値として使用される可能性があり、 border-color のような他の色に関するプロパティの既定値にもなったりします。

<br>


***



### 取り消し線

```html
<html>
  <body>
    <p>おはようございます。<s>いいお天気ですね。</s></p>
  </body>
</html>

```

ー  
結果

<img width="316" alt="スクリーンショット 2022-04-14 7 55 30" src="https://user-images.githubusercontent.com/45248018/163283035-2b1f8768-bc27-4260-978d-06060233b612.png">

ー  

[s](https://developer.mozilla.org/ja/docs/Web/HTML/Element/s)
> HTML の s 要素は取り消し線を引いた文字列を表示します。 s 要素はすでに適切または正確ではなくなった事柄を表現します。しかし、文書の修正を示す場合、 s 要素は適切ではありません。この場合は del と ins の方が適しているので、こちらを使用してください。


***

### 下線

```html
<html>
  <body>
    <p>おはようございます。いいお天気ですね。</p>
  </body>
</html>

```


```css
p{
  text-decoration: underline;
}

```

ー  
結果

<img width="324" alt="スクリーンショット 2022-04-14 13 10 02" src="https://user-images.githubusercontent.com/45248018/163312139-6c20f32c-39ee-4d09-b110-844d4018e97c.png">

ー  

[text-decoration](https://developer.mozilla.org/ja/docs/Web/CSS/text-decoration)
> text-decoration は CSS の一括指定プロパティで、テキストの装飾的な線の表示を設定します。これは text-decoration-line、text-decoration-color、text-decoration-style およびさらに新しい text-decoration-thickness プロパティの一括指定です。


***

### 削除済み文字列要素

```html
<html>
  <body>
    <p>おはようございます。<del>いいお天気ですね。</del></p>
  </body>
</html>
```

```css
del{
  text-decoration: line-through;
  background-color:blue;
  color: white;
}

```

ー  
結果
  
<img width="319" alt="スクリーンショット 2022-04-14 8 06 30" src="https://user-images.githubusercontent.com/45248018/163284272-1408842e-ae6e-4062-964b-ab54c09d5895.png">

ー  

[del: 削除済み文字列要素](https://developer.mozilla.org/ja/docs/Web/HTML/Element/del)
> HTML の del 要素は、文書から削除された文字列の範囲を表します。これは例えば、「変更の追跡」や、ソースコードの差分情報を描画するときに使用することができます。 ins 要素は逆の目的に、文書に追加された文字列を示すために用いることができます。


[text-decoration-line](https://developer.mozilla.org/ja/docs/Web/CSS/text-decoration-line)
> text-decoration-line は CSS のプロパティで、下線や上線など、要素内の文字列に使われる装飾の種類を設定します。


[background-color](https://developer.mozilla.org/ja/docs/Web/CSS/background-color)
> CSS の background-color プロパティは、要素の背景色を設定します。


<br>

***

### ins


```html
<html>
  <body>
    <ins>おはようございます。</ins>
    <del>こんにちは。</del>
  </body>
</html>

```
 

```css
del {
    background-color: #fbb;
}

ins {
    background-color: #d4fcbc;
}

```

ー  
結果  

<img width="273" alt="スクリーンショット 2022-04-14 8 32 05" src="https://user-images.githubusercontent.com/45248018/163286384-ee5e3bf8-15fc-48cb-8213-f1b68d621f5c.png">

ー  


[ins](https://developer.mozilla.org/ja/docs/Web/HTML/Element/ins)
> HTML の ins 要素は、文書に追加されたテキストの範囲を表します。同様に、 del 要素を使用して文書から削除されたテキストの範囲を表すことができます。

