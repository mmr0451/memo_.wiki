### 目次
1. フレーム
1. ダイアログ
1. 変数
1. テキストボックス
1. ボタン
1. 入力
1. アートボード


***


```jsx
Test_jsx: {
    // ここに内容を書く
}
```


```jsx
ArtBoard_Simple_Create: {
    
    // dialog [x,y,x,y] [左上のx,左上のy、右下のx,右下のy]
    // この場合は「横270 x　縦310」になる。
    var dialog = new Window("dialog","アートボードを作成",[0,0,270,310]);

    
    // button [x,y,x,y] [左上のx,左上のy、右下のx,右下のy]
    var btnCancel = dialog.add("button",[10,160+100,130,190+100],"Cancel",{name:'cancel'});//OK
    var btnOK = dialog.add("button",[140,160+100,260,190+100],"OK",{name:'ok'});
    
    
    // 横幅
    // ウインドウに固定文字を追加
    dialog.add ("statictext", [50,10,90,40], "横");
    // 個数nの入力テキストボックスを追加
    var w_size = dialog.add("edittext",[110,10,200,40],"100");
    

    // 縦幅
    dialog.add ("statictext", [50,10+50,90,50+40], "縦");
    var y_size = dialog.add("edittext",[110,10+50,200,50+40],"200");

    // アートボード数
    dialog.add ("statictext", [50,10+100,90,50+90], "個数");
    var artboard_size = dialog.add("edittext",[110,10+100,200,50+90],"8");

    // 間隔
    dialog.add ("statictext", [50,10+150,90,50+140], "間隔");
    var margin_size = dialog.add("edittext",[110,10+150,200,50+140],"10");

    // 初期ボードを削除するか否か
    dialog.add ("statictext", [20,10+205,210,245], "最初のボードを削除する");
    var objBtn02= dialog.add("checkbox",[200,220,300,240]);
    

    // OKボタンを押したら、以下の処理を行いアートボードを作成する
    btnOK.onClick = function() {

        // 存在するアートボードをいれる
        var doc = app.activeDocument;

        // 入力した数値を保持する。
        w_num =  eval(w_size.text);
        h_num =  eval(y_size.text);
        artboard_num =  eval(artboard_size.text);
        margin_num =  eval(margin_size.text);


        
        // 入力された数値が抜けている場合、注意を促す。(もっと賢い書き方があるような気がする。)
        if (w_num == undefined || h_num == undefined || artboard_num == undefined || margin_num == undefined) {
            alert ("数字を入力してね", "注意してください");
            //alert ("アートボードが描画範囲外にでている", "注意してください");
            // 入力されていない場合は戻る
            return;
        }

        // 作るアートボードの数
        var CREATE_NUM = artboard_num;
        // アートボードの隙間　よこ
        var MARGIN_X = margin_num;
        // アートボードの隙間　たて　　(たくさんの行を作るなら必要かもしれないけど。今は保留。)
        var MARGIN_Y = 100;


        // すでにあるアートボード [カッコの中の最大値 (0,アートボードの総数 - 作るアートボードの数)]アートボードのサイズ？
        var prevRect = doc.artboards[Math.max(0, doc.artboards.length - CREATE_NUM)].artboardRect;

        // prevRect[x1,y1,x2,y2]
        // (本来は[x,y,x,y]だけど、わかりやすさのために[x1,y1,x2,y2]と表記)
        // firstX = prevRect[x1]
        // firstY = prevRect[x2]
        // firstY = X2 - 100
        var firstX = prevRect[0];
        var firstY = prevRect[3] - MARGIN_Y;

        for (var m = 0; m < CREATE_NUM; m++) {

            
            //alert(firstX + (w + MARGIN_X) * m);
            doc.artboards.add(
                [
                    firstX + (w_num + MARGIN_X) * m,
                    firstY,
                    firstX + (w_num + MARGIN_X) * m + w_num,
                    firstY - h_num
                ]
            );
            
        }
        
        if (objBtn02.value == true) {
            // 初期のアートボードを削除する
            doc.artboards[0].remove();
        } else {
            // チェックが入ってない場合は削除しないよ
        }
        

        { dialog.close(); }//ダイアログを閉じる

    }

    

    //キャンセルの処理
    btnCancel.onClick = function(){ dialog.close(); }

    // ダイアログ表示位置をモニターの中心に移動(デフォルトは左上基準)
    dialog.center();

    // 作成したダイアログを表示
    dialog.show();


}
```
