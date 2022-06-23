### 目次
1. [table_簡単な形](#table_簡単な形)
1. [table_簡単な形](#table_簡単な形)



<br>

***

### table_簡単な形

```html

<table>
    <tbody>
        <tr>
            <td>あいうえお</td>
            <td>かきくけこ</td>
        </tr>
        <tr>
            <td>たちつてと</td>
            <td>さしすせそ</td>
        </tr>
    </tbody>
</table>


```

```css

/*セル境界を共有*/
table {
  border-collapse: collapse;
}


/*一本線表示*/
td {
    border: 1px solid #333;
}


```

ー  
結果

<img width="177" alt="スクリーンショット 2022-06-23 14 02 59" src="https://user-images.githubusercontent.com/45248018/175217386-b0779211-6093-4a42-8c6f-c70d93740a3e.png">


ー  


[border-collapse](https://developer.mozilla.org/ja/docs/Web/CSS/border-collapse)
> border-collapse は [CSS](https://developer.mozilla.org/ja/docs/Web/CSS) のプロパティで、表 [table](https://developer.mozilla.org/ja/docs/Web/HTML/Element/table)の中のセルが境界を共有するか分離するかを設定します。

[border](https://developer.mozilla.org/ja/docs/Web/CSS/border)
> border は [CSS](https://developer.mozilla.org/ja/docs/Web/CSS) の [一括指定](https://developer.mozilla.org/ja/docs/Web/CSS/Shorthand_properties)プロパティで、要素の境界を設定します。これは [border-width](https://developer.mozilla.org/ja/docs/Web/CSS/border-width), [border-style](https://developer.mozilla.org/ja/docs/Web/CSS/border-style), [border-color](https://developer.mozilla.org/ja/docs/Web/CSS/border-color) の値を設定します。

[tr](https://html-coding.co.jp/annex/dictionary/html/tr/)
> 「TR」とは「table row」の略で表の行部分（横方向）を指定するタグです。

[td](https://html-coding.co.jp/annex/dictionary/html/td/)
> 「TD」とは「table data」の略で、テーブルセルの内容を指定します。

***

### 列を指定

```html

<table>
    <tbody>
        <tr>
            <td>あいうえお</td>
            <td>かきくけこ</td>
        </tr>
        <tr>
            <td>たちつてと</td>
            <td>さしすせそ</td>
        </tr>
        <tr>
            <td>なにぬねの</td>
            <td>はひふへほ</td>
        </tr>
    </tbody>
</table>


```

```css

/*セル境界を共有*/
table {
  border-collapse: collapse;
}

/*一本線表示*/
td {
    border: 1px solid #333;
}

/*一列目*/
table tr td:nth-of-type(1){
  background-color:gray;
}


```

ー  
結果

<img width="177" alt="スクリーンショット 2022-06-23 15 41 03" src="https://user-images.githubusercontent.com/45248018/175232268-c7c99216-a0d1-434e-b9f9-3ef8e7ed7498.png">


ー  


[:nth-of-type()](https://developer.mozilla.org/ja/docs/Web/CSS/:nth-of-type)
> 引用

