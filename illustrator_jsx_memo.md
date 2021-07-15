### 目次
1. フレーム
1. ダイアログ
1. 変数
1. テキストボックス
1. ボタン
1. 入力
1. アートボード


***

**フレーム**

```jsx
Test_jsx: {
    // ここに内容を書く
}
```


***

**ダイアログ**

```jsx
Test_jsx: {
    
    // dialog [x,y,x,y] [左上のx,左上のy、右下のx,右下のy]
    // この場合は「横300 x　縦200」になる
    var dialog = new Window("dialog","アートボードを作成",[0,0,300,200]);

    // button [x,y,x,y] [左上のx,左上のy、右下のx,右下のy]
    // ダイアログの左上を基点に「横100 x 縦50」のボタンが表示される
    // ボタンの中のテキストは「"Cancel"」の中身を変更すればOK
    var btn_cancel = dialog.add("button",[0,0,100,50],"Cancel",{name:'cancel'});

    // キャンセルの処理
    // ダイアログを出したあとに、ウィンドウを閉じる処理を書かないと再起動が必要になる
    // 非常に注意してください
    btn_cancel.onClick = function(){ dialog.close(); }

    // ダイアログ表示位置をモニターの中心に移動(デフォルトは左上基準)
    dialog.center();

    // 作成したダイアログを表示
    dialog.show();

}
```
