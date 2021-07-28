### 目次
1. [フレーム](#フレーム)
1. [ダイアログとボタン](#ダイアログとボタン)
1. [テキスト表示](#テキスト表示)
1. [アラート](#アラート)
1. [入力](#入力)
1. [アートボード追加](#アートボード追加)
1. [アートボード削除](#アートボード削除)
1. [アートボード名一括変換](#アートボード名一括変換)
1. [お世話になった記事](#お世話になった記事)


***


### フレーム

```jsx
Test_jsx: {

    // ここに内容を書く

}
```
うーむ。  
もしかして書かなくてもいいのでしょうか？

***


### ダイアログとボタン

```jsx
Test_jsx: {
    
    // dialog [x,y,x,y] 基点について[左上のx,左上のy、右下のx,右下のy]
    // この場合はダイアログのサイズが「横300 x　縦200」になる
    // ややこしいんですが、左上の座標は0で、右下の座標がX300Y200ということ
    // ダイアログのテキストは「"アートボードを作成"」の中身を変更すればOK
    var dialog = new Window("dialog","アートボードを作成",[0,0,300,200]);

    // button [x,y,x,y] [左上のx,左上のy、右下のx,右下のy]
    // ダイアログの左上を基点に「横100 x 縦50」サイズのボタンが表示される
    // ボタンの中のテキストは「"Cancel"」の中身を変更すればOK
    var btn_cancel = dialog.add("button",[0,0,100,50],"Cancel",{name:'cancel'});

    // キャンセルの処理
    // ウィンドウを閉じる処理を書かないとイラレを強制終了することになる(ダイアログを閉じる方法がないので)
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

    // cancel　これがないと、ダイアログを閉じれないので気をつけてください
    btn_cancel.onClick = function(){ dialog.close(); }

    // dialog center
    dialog.center();

    // dialog show
    dialog.show();

}
```

<img width="412" alt="スクリーンショット 2021-07-16 15 26 15" src="https://user-images.githubusercontent.com/45248018/125903393-a651f554-8775-4728-b5cc-70575db11502.png">


***



### アラート


```jsx
Test_jsx: {
    
    // これは閉じる処理は必要ないです
    alert ("なにかを注意してください", "タイトル");

}
```

<img width="532" alt="スクリーンショット 2021-07-16 21 40 14" src="https://user-images.githubusercontent.com/45248018/125949132-29e7ae33-98dc-44de-a6c3-ccea7a093f77.png">

[alertのtitleが表示されないのはmacだからだそうです。](https://www.m2design.co.jp/m2lab/2017/06/19/ktips-ai-02-script/)


***


### 入力

```jsx
Test_jsx: {
    
    // dialog
    var dialog = new Window("dialog","アートボードを作成",[0,0,300,200]);

    // text
    dialog.add ("statictext", [0,0,90,40], "テキスト");

    // 入力部分を追加
    // 「"100"」の部分はデフォルトの数値
    // ("edittext",[90,0,140,40])で、空欄
    // ("edittext",[90,0,140,40],"")でもOK
    var text_box = dialog.add("edittext",[90,0,140,40],"100");

    // button
    var btn_cancel = dialog.add("button",[0,50,100,100],"Ok",{name:'ok'});
    
    // ok
    // アラートが出るようにして、入力した数字を確認する
    btn_cancel.onClick = function(){
        
        // 入力したテキストを数字に変換
        var input_num = parseInt(text_box.text);
        // アラートで、入力したテキストを表示
        alert(input_num);

        // ダイアログを閉じる
        dialog.close();
    }

    // dialog center
    dialog.center();

    // dialog show
    dialog.show();

}
```

<img width="412" alt="スクリーンショット 2021-07-16 16 48 54" src="https://user-images.githubusercontent.com/45248018/125913377-2ed55b5d-10e2-47da-bb5c-ea5c125fb77f.png">

<img width="532" alt="スクリーンショット 2021-07-20 14 23 17" src="https://user-images.githubusercontent.com/45248018/126266367-3b02bd4a-57b4-4326-810b-40cee14e2a50.png">


***


### アートボード追加


```jsx
Test_jsx: {
    
    // ほとんどこの人の記事を参考にしています。これ読んだほうがわかりやすいです。
    // Illustratorのアートボードを自動作成するツールを作ってみた。
    // https://qiita.com/onebitious/items/f855ecd1dd7d6c422b2c
    

    // ドキュメント
    var doc = app.activeDocument;
    // アートボード
    var board = doc.artboards;


    // アートボードのインデックス
    // 公式ドキュメントより　getActiveArtboardIndex
    // 「Retrieves the index position of the active artboard in the document's list. Returns the 0-based index.」
    // 「リスト内のアクティブなアートボードの0番目を返す(と思う)」この場合、新規作成で作ったアートボードのこと
    var index = board.getActiveArtboardIndex(); 

    // アートボードの座標
    // 公式ドキュメントより　artboardRect
    // 「Size and position of the artboard.」
    // 「アートボードのサイズと位置」
    var boardRect = doc.artboards[index].artboardRect; 


    // 座標取得
    var X1 = boardRect[0]; //左上のX座標
    var Y1 = boardRect[1]; //左上のY座標
    var X2 = boardRect[2]; //右下のX座標
    var Y2 = boardRect[3]; //右下のY座標

    // アラートで中の数字が見たいときは、こんな感じ
    alert (boardRect, "ここにテキストを書いても表示されない、なんでだろうね");

    // アートボードの幅と高さを取得
    var boardW = X2 - X1; //アートボードの横幅
    var boardH = Y2 - Y1; //アートボードの高さ


    // アートボードの間隔
    // 縦横と別で指定したい場合は、もう一つ変数を作ればOK
    // 今は縦横共通で、50の隙間を作るようにしている
    var margin_num = 50;


    // 初期のアートボードの横にアートボードを追加
    // ([X1 + (boardW + margin_num)]) は、こんな感じ ([左上のX座標 + (アートボードの横幅 + アートボードの隙間)])
    board.add([X1 + (boardW + margin_num), Y1, X2 + (boardW + margin_num), Y2]);

    /*
    // 下に追加する場合はこっち
    // 初期のアートボードの下にアートボードを追加
    board.add([X1, Y1 + (boardH - margin_num), X2, Y2 + (boardH - margin_num)]);
    */

}
```

  
アラートを出したらこんな感じ(中の数字は環境によって違います。)  
<img width="532" alt="スクリーンショット 2021-07-19 21 30 39" src="https://user-images.githubusercontent.com/45248018/126161981-a11715dd-812a-4e44-b7d6-c8f9b5744dbf.png">



***


### アートボード削除


```jsx
Test_jsx: {
    
    // 存在するアートボードをいれる
    var doc = app.activeDocument;
    
    // アートボードの0番目を削除する
    // [0,1,2,3,4,...]と割り振られるので、0はアートボード1番目になる
    // 消したいアートボードを指定するなら、工夫が必要になる
    doc.artboards[0].remove();


    // アートボードが1つしかない場合は、エラーが出るよ

}
```


***


### アートボード名一括変換


```jsx
Test_jsx: {
    
    // ダイアログを作成
    var dialog = new Window("dialog","アートボード名を一括変更",[0,0,270,150]);

    // ボタンを作成
    var btnCancel = dialog.add("button",[10,100,130,130],"Cancel",{name:'cancel'});
    var btnOK = dialog.add("button",[140,100,260,130],"OK",{name:'ok'});

    // 入力ボックスを追加
    var name_box = dialog.add("edittext",[30,30,180,60],"アートボード名");
    // 固定文字を追加
    dialog.add ("statictext", [200,30,250,60], "+ 連番");
    

    // OKボタンが押されたら実行する
    btnOK.onClick = function() {
        // アートボードの名前を表示
        var doc_b = activeDocument.artboards;
        //現在のアートボード名を確認
        var checkName = doc_b;
 

        // 入力した文字
        var string1 = String(name_box.text);
 
        // アートボードの総数を取得
        var doc = app.activeDocument;
        // doc.artboards.lengthで、アートボードの数がわかる
        var artbord_length = doc.artboards.length;
        
        // アートボードの名前を変更
        // iがアートボードの数より大きくなるまで繰り返す
        // checkName[]　アートボードは0,1,2,3...と続いているので、iの数値と同時に上昇していくように
        // checkName[i].name = string1 + (i + 1)　最終的な名前 string1(入力した文字) + (i + 1)
        for (var i=0; i<artbord_length; i++) {
            checkName[i].name = string1 + (i + 1);
        }

        // 忘れずにダイアログを閉じる処理を描く
        // 閉じないと処理が終わったのに、ダイアログが残るので
        dialog.close();
    }


    
    //キャンセルの処理
    btnCancel.onClick = function(){
        dialog.close();
    }
    // これでもOK(改行していないだけ)
    //btnCancel.onClick = function(){dialog.close();}

    // ダイアログ表示位置をモニターの中心に移動(デフォルトは左上)
    dialog.center();

    // 作成したダイアログを表示
    dialog.show();

}
```

<img width="382" alt="スクリーンショット 2021-07-28 14 36 19" src="https://user-images.githubusercontent.com/45248018/127269654-20cb2a5d-c24e-4267-b316-85059077f3bf.png">

  
　ちなみに、アートボードオプションから一括で名前が変更できます。  
「名前」 + 「-1」　という感じになる。  
<img width="369" alt="スクリーンショット 2021-07-28 14 43 05" src="https://user-images.githubusercontent.com/45248018/127269897-6836f470-0563-465d-a187-868c640cb7b4.png">


***


### お世話になった記事

  
公式のドキュメント  
気になるワードを検索してみよう。  
[ILLUSTRATOR SCRIPTING](https://www.adobe.com/devnet/illustrator/scripting.html)
  

丁寧に書いてあって、すごくわかりやすいです。  
[Illustratorのアートボードを自動作成するツールを作ってみた。](https://qiita.com/onebitious/items/f855ecd1dd7d6c422b2c)
  

アラートの種類について参考にしました。  
[Kの小技 Illustrator-02 スクリプトで規則正しくオブジェクトを描画](https://www.m2design.co.jp/m2lab/2017/06/19/ktips-ai-02-script/)

  
おおよそ欲しいプラグインがあると思う。  
[三階ラボ](https://3fl.jp/d/is/)

すごい  
[s.h's page - [Illustrator] JavaScript scripts](http://shspage.com/aijs/)