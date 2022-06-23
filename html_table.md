### 目次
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
> border-collapse は [CSS](https://developer.mozilla.org/ja/docs/Web/CSS) のプロパティで、表 ([<table>](https://developer.mozilla.org/ja/docs/Web/HTML/Element/table)) の中のセルが境界を共有するか分離するかを設定します。


***