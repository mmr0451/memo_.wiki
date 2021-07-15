**環境**

  

macOS Mojave 10.14.3

  

magicavoxel 0.99.4

  

unity 2019.4.23f1

  


***


**magicavoxelから、objを書き出す。**

  
右下にexportがある。
<img width="1162" alt="image_1" src="https://user-images.githubusercontent.com/45248018/112669022-8872c080-8ea2-11eb-9a80-09588d03b993.png">


***


**blenderから、objを開く。**

  
blenderは優しくないので、importを選んで読み込む。
<img width="1680" alt="image_2" src="https://user-images.githubusercontent.com/45248018/112669799-747b8e80-8ea3-11eb-8d7b-4ef8b4a1f37d.png">


***


**blenderで原点を真ん中にする。以下、原点を動かすのに必要な部分について。**

  
うきわマークを動かして、自由な位置に原点を移動する。
<div align="left">
<img width="325" alt="image_15" src="https://user-images.githubusercontent.com/45248018/112672768-3d0ee100-8ea7-11eb-8072-9bcf2478cb39.png">
</div>


***


すごくややこしいけど、トランスフォームはオブジェクトそのものの位置です。(うきわマークで動かす座標とは別。)
<img width="887" alt="image_11" src="https://user-images.githubusercontent.com/45248018/112673521-2ae17280-8ea8-11eb-8e09-a736698b05ab.png">



***

画面右側にあるツールを表示すると、3Dカーソル(うきわマークの座標が表示される。)
<div align="left">
<img width="258" alt="image_10" src="https://user-images.githubusercontent.com/45248018/112673964-b2c77c80-8ea8-11eb-9ce5-eaf562966d73.png">
</div>


***

画面上部にある磁石アイコンが、吸着する設定です。(エッジベース/頂点ベース/...)
<div align="left">
<img width="325" alt="image_7" src="https://user-images.githubusercontent.com/45248018/112674196-f91cdb80-8ea8-11eb-808d-b4c10cc10edd.png">
</div>


***

オブジェクトの表示(横から/前から/フリー)
<div align="left">
<img width="626" alt="image_5" src="https://user-images.githubusercontent.com/45248018/112674380-35e8d280-8ea9-11eb-824e-46e97d92c95c.png">
</div>

***

移動した3Dカーソルを基準に、原点を移動させるとき。
<div align="left">
<img width="512" alt="image_3" src="https://user-images.githubusercontent.com/45248018/112674554-69c3f800-8ea9-11eb-9778-b5f3c110fdd1.png">

***

FBXを書き出すとき。一番下の設定を変更する。コピーを選んで、右のアイコンを押す。(青くなっていればOK)　テクスチャを保持するために必要。
[参考](https://note.com/tuntun_iyan/n/n4e2950de9c1d)
<div align="left">
<img width="243" alt="image_16" src="https://user-images.githubusercontent.com/45248018/112674748-a42d9500-8ea9-11eb-88c5-aece97acff9c.png">
</div>


***

**mixamoで骨を入れる。**

  

書き出したFBXをmixamoへ持っていく。
[mixamo](https://www.mixamo.com/#/)
<div align="left">
<img width="1280" alt="image_12" src="https://user-images.githubusercontent.com/45248018/112675095-11d9c100-8eaa-11eb-8fbe-e3f1e5d8a670.png">
</div>

***


指示にしたがって、基準点をつけていく。このとき、骨の数は少なくていいので、「No Fingers(25)」を選ぶ。
<div align="left">
<img width="955" alt="image_6" src="https://user-images.githubusercontent.com/45248018/112675489-8f9dcc80-8eaa-11eb-84b2-61e64f83081d.png">


***


処理が終わったら、DLする。
<div align="left">
<img width="1073" alt="image_22" src="https://user-images.githubusercontent.com/45248018/112675658-c83da600-8eaa-11eb-94b3-e1bbca8317e5.png">
</div>

***

**unityでFBXをVRMに変換する。**

  

ここから、必要なパッケージをDLする。
[VRM package](https://github.com/vrm-c/UniVRM/releases)
[　　この記事を読めば、大丈夫だと思う。](https://medium.com/tichise/cluster%E7%94%A8%E3%81%AEvrm%E3%83%A2%E3%83%87%E3%83%AB%E3%82%92%E8%87%AA%E4%BD%9C3d%E3%83%A2%E3%83%87%E3%83%AB%E3%81%8B%E3%82%89%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95-5ce777283290)
<div align="left">
<img width="986" alt="image_30" src="https://user-images.githubusercontent.com/45248018/112675983-36826880-8eab-11eb-9bbe-2ee3cd651289.png">
</div>


***


unityのverは上のURLを参考にする。今回は「2019.4.23f1」で進めました。
<div align="left">
<img width="774" alt="image_32" src="https://user-images.githubusercontent.com/45248018/112676268-91b45b00-8eab-11eb-8565-50c65a7a0105.png">
</div>


***


magicavoxelでobjを書き出したときのtextureも、忘れずにunityに入れる。
<div align="left">
<img width="745" alt="image_19" src="https://user-images.githubusercontent.com/45248018/112676512-de983180-8eab-11eb-90f1-9a6a5d14d031.png">
</div>

***


参考にしたURL一覧

  

[magicavoxelの使い方](https://webkid.co.jp/blog/magicavoxel1/)
<div align="left">

  

[magicavoxelをDLしたけど、画面が真っ暗な場合](https://qiita.com/sanpeita/items/197ab8bf62bb8e220691)
<div align="left">

  

[magicavoxelでY軸を0にする方法(Xは横3pxだと真ん中にできないのでblenderで調整が必要)](https://thebitcave.gitbook.io/magicavoxel-resources/exporting-models/magicavoxel-to-unity)
<div align="left">


