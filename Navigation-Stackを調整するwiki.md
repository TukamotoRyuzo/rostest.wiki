# これは何？
ROSで自動走行といえばNavigation Stack。  
Navigation Stackを実機で動かせるようにし、パラメータをどのように調整するかを示します。

## ロボット仕様
* モータドライバ：YP-Spur
* OS：Ubuntu16.04 LTS
* ROS version：Kinetic Kame

## 目次
1. 導入：とにかくNavigation Stackを試す  
2. 実機で動くように設定する
3. シミュレータと実機で切り替えて動くようにする
4. パラメータ調整を高速化する

## 導入：とにかくNavigation Stackを試す  
株式会社ブリリアントサービス様が提供している非常に有用なページを紹介します。  
この通りにすればとりあえずNavigation Stackは動きます。  
[ROSで始めるロボティクス（1） ー The Robot Operating System](http://bril-tech.blogspot.jp/2016/10/ros1-robot-operating-system.html)
  
  
しかし、このチュートリアルではNavigation Stackを実機を動かす設定までは進みませんので、それは自分で行う必要があります。

2. 