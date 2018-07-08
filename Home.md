# これは何？
「障害物にぶつからないように目的地まで移動するロボット」に搭載するプログラムを１年間で作りました。
ROSのNavigation Stackを使ったのですが、日本語の資料が少なく、個人的には使い方が難しかったので、資料の足しになればと思い書きました。  
どのようにしてNavigation Stackを実機で動かせるようにし、パラメータを調整したかを示します。

## ロボット仕様
* モータドライバ：YP-Spur
* OS：Ubuntu16.04 LTS
* ROS version：Kinetic Kame

## 目次
0. [ROSの基礎知識を習得する(ROS初心者の場合)](https://github.com/TukamotoRyuzo/rostest/wiki/0.-ROS%E3%81%AE%E5%9F%BA%E7%A4%8E%E7%9F%A5%E8%AD%98%E3%82%92%E7%BF%92%E5%BE%97%E3%81%99%E3%82%8B(ROS%E5%88%9D%E5%BF%83%E8%80%85%E3%81%AE%E5%A0%B4%E5%90%88))
1. [とにかくNavigation Stackを試す ](https://github.com/TukamotoRyuzo/rostest/wiki/1.-%E3%81%A8%E3%81%AB%E3%81%8B%E3%81%8FNavigation-Stack%E3%82%92%E8%A9%A6%E3%81%99) 
2. [実機で動くように設定する](https://github.com/TukamotoRyuzo/rostest/wiki/2.-%E5%AE%9F%E6%A9%9F%E3%81%A7%E5%8B%95%E3%81%8F%E3%82%88%E3%81%86%E3%81%AB%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)
3. [シミュレータと実機で切り替えて動くようにする](https://github.com/TukamotoRyuzo/rostest/wiki/3.-%E3%82%B7%E3%83%9F%E3%83%A5%E3%83%AC%E3%83%BC%E3%82%BF%E3%81%A8%E5%AE%9F%E6%A9%9F%E3%81%A7%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%81%A6%E5%8B%95%E3%81%8F%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B)
4. [パラメータ調整を高速化する](https://github.com/TukamotoRyuzo/rostest/wiki/4.-%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E8%AA%BF%E6%95%B4%E3%82%92%E9%AB%98%E9%80%9F%E5%8C%96%E3%81%99%E3%82%8B)