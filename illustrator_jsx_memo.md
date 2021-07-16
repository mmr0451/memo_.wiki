### 目次
1. [フレーム](#フレーム)
1. [ダイアログとボタン](#ダイアログとボタン)
1. [テキスト表示](#テキスト表示)
1. [入力](#入力)
1. [アラート](#アラート)
1. 変数
1. アートボード作成/削除


***


### フレーム

```jsx
Test_jsx: {

    // ここに内容を書く

}
```


***


### ダイアログとボタン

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

<img width="412" alt="2021-07-15 17 27 33" src="https://user-images.githubusercontent.com/45248018/125759602-866b714e-9473-41f5-a0ad-f3986ccd4561.png">


***


### テキスト表示

```jsx
Test_jsx: {
    
    // dialog
    var dialog = new Window("dialog","アートボードを作成",[0,0,300,200]);

    // ダイアログにテキストを追加
    // 表示したい文章は「"テキスト"」を変更すればOK
    dialog.add ("statictext", [0,0,90,40], "テキスト");

    // button
    // このままだと、ボタンとテキストが重なるのでY軸をずらす
    // (もっといい方法がある気がするので知っていたら教えて下さい)
    var btn_cancel = dialog.add("button",[0,50,100,100],"Cancel",{name:'cancel'});
    // もとの座標
    //var btn_cancel = dialog.add("button",[0,0,100,50],"Cancel",{name:'cancel'});

    // cancel
    btn_cancel.onClick = function(){ dialog.close(); }

    // dialog center
    dialog.center();

    // dialog show
    dialog.show();

}
```

<img width="412" alt="スクリーンショット 2021-07-16 15 26 15" src="https://user-images.githubusercontent.com/45248018/125903393-a651f554-8775-4728-b5cc-70575db11502.png">


***


### 入力

```jsx
Test_jsx: {
    
    // dialog
    // 今気がついたのですが、「"アートボードを作成"」の部分が、ダイアログのタイトルになります
    var dialog = new Window("dialog","アートボードを作成",[0,0,300,200]);

    // text
    dialog.add ("statictext", [0,0,90,40], "テキスト");

    // 入力部分を追加
    // 「"100"」の部分はデフォルトの数値
    // ("edittext",[90,0,140,40])で、空欄
    // ("edittext",[90,0,140,40],"")でもOK
    var empty_box = dialog.add("edittext",[90,0,140,40],"100");

    // button
    var btn_cancel = dialog.add("button",[0,50,100,100],"Cancel",{name:'cancel'});
    
    // cancel
    btn_cancel.onClick = function(){ dialog.close(); }

    // dialog center
    dialog.center();

    // dialog show
    dialog.show();

}
```

<img width="412" alt="スクリーンショット 2021-07-16 16 48 54" src="https://user-images.githubusercontent.com/45248018/125913377-2ed55b5d-10e2-47da-bb5c-ea5c125fb77f.png">


***


### アラート


```jsx
Test_jsx: {
    
    // dialog
    // 今気がついたのですが、「"アートボードを作成"」の部分が、ダイアログのタイトルになります
    var dialog = new Window("dialog","アートボードを作成",[0,0,300,200]);

    // text
    dialog.add ("statictext", [0,0,90,40], "テキスト");

    // input box
    var empty_box = dialog.add("edittext",[90,0,140,40],"100");

    // cancel button
    var btn_cancel = dialog.add("button",[0,50,100,100],"Cancel",{name:'cancel'});


    // キャンセルボタンを押すとアラートが表示される
    btn_cancel.onClick = function() {
        alert ("なにかを注意してください", "タイトル");
        dialog.close();
    }


    // dialog center
    dialog.center();

    // dialog show
    dialog.show();

}
```

[alertのtitleが表示されないのはmacだからだそうです。](https://www.m2design.co.jp/m2lab/2017/06/19/ktips-ai-02-script/)


