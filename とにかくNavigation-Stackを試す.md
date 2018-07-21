# Navigation Stackを動かしてみる

[ROSで始めるロボティクス(1)～(8)](http://bril-tech.blogspot.jp/2016)  

このチュートリアルを読んで進めてください。株式会社ブリリアントサービス様が提供している非常に有用なページです。  
実機はなくても大丈夫です。(1)～(8)まで読めば`gazebo`上で`Navigation`が動きます。

接客ロボットで使った`rostest`パッケージも上記チュートリアルに従って基本形を作りました。  
（構成を少し変えていますが，ほぼ一緒です）
  
上記サイトでは細かい原理の説明を省いて、とにかく動かすことを目標に書かれています。

Navigation Stackは以下のような構成で動いていることを知って置いてください。

 ![](http://wiki.ros.org/ja/navigation/Tutorials/RobotSetup?action=AttachFile&do=get&target=overview_tf.png)  
図1 Navigation Stack  

日本語化すると、「図2 Navigation Stack 日本語版」となります。

![](https://raw.githubusercontent.com/TukamotoRyuzo/rostest/assets/file1.png)  
図2 Navigation Stack 日本語版  
  
細かい原理については「実機で動くように設定する」で解説しますが，原理を理解していなくても動きを改善することはできますので，先にパラメータ調整をします。
