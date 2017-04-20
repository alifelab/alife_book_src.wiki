# 数値計算のチュートリアル

**!!編集中!!**

０からLorenz eq.とGray-Scott modelをシミュレーションできるようになるまで。

説明するべき内容

- 常微分方程式
- 偏微分方程式
- オイラー法
- 拡散方程式
- 拡散方程式の１次解法

## オイラー法
![](http://mathurl.com/kafetjk.png)

ここで今,時刻tでのxの値x(t)が分かっている.知りたいのは、その後ｘがどのように変化していくか.
x(t)をテイラー展開して,⊿t^2以下の項を無視すると、

![](http://mathurl.com/jvzsqx5.png)

となる.
これで、最初の微分方程式と、x(t)の値からx(t+⊿t)の値が求まり、同様にx(t+2⊿t), x(t+3⊿t)...と,xの変化を計算することができる.

## 離散と連続
![](http://mathurl.com/k54u3t4.png)

![](http://mathurl.com/mc5al2n.png)


## ロジスティック方程式

![](http://mathurl.com/mq62uru.png)

## 拡散方程式

![](http://mathurl.com/n387abh.png)

## ローレンツ方程式

![](http://mathurl.com/mshdhew.png)
