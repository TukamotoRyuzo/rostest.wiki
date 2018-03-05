# これは何？
「障害物にぶつからないように目的地まで移動するロボット」に搭載するプログラムを１年間で作りました。
ROSのNavigation Stackを使ったのですが、日本語の資料が少なく、個人的には使い方が難しかったので、資料の足しになればと思い書きました。  
どのようにしてNavigation Stackを実機で動かせるようにし、パラメータを調整したかを示します。

## ロボット仕様
* モータドライバ：YP-Spur
* OS：Ubuntu16.04 LTS
* ROS version：Kinetic Kame

## 目次
1. [とにかくNavigation Stackを試す ](https://github.com/TukamotoRyuzo/rostest/wiki/1.-%E3%81%A8%E3%81%AB%E3%81%8B%E3%81%8FNavigation-Stack%E3%82%92%E8%A9%A6%E3%81%99) 
2. [実機で動くように設定する](https://github.com/TukamotoRyuzo/rostest/wiki/%E5%AE%9F%E6%A9%9F%E3%81%A7%E5%8B%95%E3%81%8F%E3%82%88%E3%81%86%E3%81%AB%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)
3. [シミュレータと実機で切り替えて動くようにする](https://github.com/TukamotoRyuzo/rostest/wiki/%EF%BC%93)
4. [パラメータ調整を高速化する](https://github.com/TukamotoRyuzo/rostest/wiki/4)