# Numpyの基礎

http://www.numpy.org/

## 行列の生成

### 範囲
```python
>>> x = np.arange(10)
>>> x
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```
pythonのrange関数と同じ

```python
>>> x = np.linspace(0,5,10)
>>> x
array([ 0.        ,  0.55555556,  1.11111111,  1.66666667,  2.22222222,
        2.77777778,  3.33333333,  3.88888889,  4.44444444,  5.        ])
```
numpy.linspace(start, stop, num)で、startからstopまで線形にnum個に分割したベクトルを生成。
パラメタスペース切ったりするのに便利

https://docs.scipy.org/doc/numpy/reference/generated/numpy.linspace.html

同様に対数で切る関数もあり. デフォルトのbaseは10だが変更可能.
```python
numpy.logspace(start, stop, num, base=10.0)
```
https://docs.scipy.org/doc/numpy/reference/generated/numpy.logspace.html

### 定数で埋める
```python
np.ones((x,y))
np.zeros((x,y))
```
全て1/0で埋めたx行y列の行列を生成する。
```python
np.ones((x,y)) * a
```
とすれば、全てaで埋められる

## 行列の操作

### 要素取得・スライス

numpyの2次元行列は、x[x_start:x_stop:x_step,　y_start:y_stop:y_step]の形式で様々な部分行列へのアクセスが可能。
(各パラメタは、必要ない場合は省略も可能）

例
```python
>>> x = np.array([[1,2,3],[4,5,6],[7,8,9]])
>>> x
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
>>> x[0,:]  # 0行目の取得. 列は":"とすることで、全てを意味する
array([1, 2, 3])
>>> x[:,1]  # 1列目の取得. 行は全て
array([2, 5, 8])
>>> x[0:2,0:2]  # 0-2行, 0-2列の部分行列
array([[1, 2],
       [4, 5]])
>>> x = np.arange(10)  # 0-10までのベクトルの生成
>>> x
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
>>> x[::2]  # 2つおきに取得
array([0, 2, 4, 6, 8])
>>> x[1:5:2]  # 当然startとstopも指定可能
array([1, 3])
```


### 行列のシフト1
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

### 行列のシフト２
```
np.pad(x, n, 'edge')
```

とすると、行列を各方向にn個拡張した行列が作られる。
拡張された部分には、edgeの値が入る。

```python
x = np.array([[0, 1, 2],
              [3, 4, 5],
              [6, 7, 8]])
np.pad(x, 1, 'edge')
```
は,
```python
array([[0, 0, 1, 2, 2],
       [0, 0, 1, 2, 2],
       [3, 3, 4, 5, 5],
       [6, 6, 7, 8, 8],
       [6, 6, 7, 8, 8]])
```
となる。