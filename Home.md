# Python プログラミングの必要知識


#### 行列の生成
```python
np.ones((x,y))
np.zeros((x,y))
```
全て1/0で埋めたx行y列の行列を生成する。

#### 行列のシフト
```python
np.roll(x, n, axis)
```
行列xをaxis方向にn個ずらす。
例えば
```python
x = np.array([[0, 1, 2],
              [3, 4, 5],
              [6, 7, 8]])
```
とすると、
```
np.roll(x, 1, axis=0)
np.roll(x, 1, axis=1)
```
はそれぞれ
```python
array([[6, 7, 8],
       [0, 1, 2],
       [3, 4, 5]])
array([[2, 0, 1],
       [5, 3, 4],
       [8, 6, 7]])
```
となる。


# 数値計算のチュートリアル

**以下編集中**

０からLorenz eq.とGray-Scott modelをシミュレーションできるようになるまで。

説明するべき内容

- 常微分方程式
- 偏微分方程式
- オイラー法
- 拡散方程式
- 拡散方程式の１次解法

## 拡散方程式

![](http://mathurl.com/n387abh.png)

## ローレンツ方程式

![](http://mathurl.com/mshdhew.png)
