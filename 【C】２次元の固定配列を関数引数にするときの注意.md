# ２次元固定配列

```C
#define HEIGHt 5 //２次元配列の行の個数
#define WIDTH 6 //2次元配列の列の個数
typedef int BASE_TYPE;

BASE_TYPE Array[HEIGHT][WIDTH];
```
2次元固定配列は上記`Array`のようなデータ型。
![2次元配列](image/array.png)

上図は２次元配列のイメージ。０行０列から始まり、Height-1 行 Width-1 列まで、Width * Height 個データを格納できる。
一つ一つデータの型は、BASE_TYPEで宣言している。（特にtypedefする必要はなく、今回の例だと、いきなり`int Array[HEIGHT][WIDTH]`としてもよい。)
