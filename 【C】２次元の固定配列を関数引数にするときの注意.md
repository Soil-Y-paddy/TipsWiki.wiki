# ２次元固定配列

```C
#define HEIGHT 5 //２次元配列の行の個数
#define WIDTH 6 //2次元配列の列の個数
typedef int BASE_TYPE;

BASE_TYPE Array[HEIGHT][WIDTH];
```
2次元固定配列は上記`Array`のようなデータ型。
![2次元配列](image/array.png)

上図は２次元配列のイメージ。０行０列から始まり、Height-1 行 Width-1 列まで、Width * Height 個データを格納できる。<br>
一つ一つデータの型は、BASE_TYPEで宣言している。（特にtypedefする必要はなく、今回の例だと、いきなり`int Array[HEIGHT][WIDTH]`としてもよい。)



#問題のコード
```C
#include <stdio.h>
#define HEIGHT 5 //２次元配列の行の個数
#define WIDTH 6 //2次元配列の列の個数
typedef char BASE_TYPE;
BASE_TYPE Array[ HEIGHT ][ WIDTH ] = {
	"ABCDE",
	"FGHIJ",
	"KLMNO",
	"PQRST",
	"UVWXY",
};

// このコードではうまくいかない。
void TestFunc( BASE_TYPE **p_aryArray, int p_nHeight, int p_nWidth )
{
	//２次元配列を処理する
}

int main( void )
{
	//TestFunc( Array, HEIGHT, WIDTH ); // このコードではうまくいかない。
        // このループは意図通り実行される。
	for ( int nLen = 0; nLen < HEIGHT; nLen++ )
	{
		printf( "%s\n", Array[ nLen ] );
	}
	return 0;
}
```
２次元固定配列を何も考えずに、２次元ポインタ型の関数に入れると、うまくいかない。そして、例のように文字列配列にして使うとどツボにハマってしまう。

なお、最近のコンパイラの場合、コンパイル時に`TestFunc( Array );`の部分がエラーや警告ではねてくれる
```
重大度レベル	コード	説明	プロジェクト	ファイル	行	抑制状態
エラー (アクティブ)	E0167	型 "char (*)[6]" の引数は型 "char **" のパラメーターと互換性がありません
```
重用なのは、２次元固定配列は２次元ポインタ型ではないということである。

## 文字列配列

少し話がそれるので、小段落で文字列配列を解説する。
![文字列配列](image/strArray.png)

文字列の正体は１次元の文字(Char)配列である。よって文字列配列は、char型の２次元配列になる。<br>
配列の文字列一つを取り出すときは ` Array[0] `とすれば、0行目の0文字目のポインタが返ってくる仕掛けである。<br>
後は、`printf("%s",Array[0]);` のように文字列書式を使って出力させることができる。

# ２次元固定配列の正体

２次元固定配列の正体を調べるために、あえて２次元ポインタにキャストして、内容を見てみる
```C
#include <stdio.h>
#define HEIGHT 5 //２次元配列の行の個数
#define WIDTH 6 //2次元配列の列の個数
typedef char BASE_TYPE;
BASE_TYPE Array[ HEIGHT ][ WIDTH ] = {
	"ABCDE",
	"FGHIJ",
	"KLMNO",
	"PQRST",
	"UVWXY",
};
int main( void )
{
	//TestFunc( Array, HEIGHT, WIDTH ); // このコードではうまくいかない。
	printf( "Array    : 0x%08X\n", Array );
	for ( int nLen = 0; nLen < HEIGHT; nLen++ )
	{
		printf( "Array[%d] : 0x%08X\n", nLen ,Array[ nLen ] );// 先頭アドレスが出力される
	}
	printf( "\n" );
	char **pTest = ( char** ) Array;
	for ( int nLen = 0; nLen < HEIGHT; nLen++ )
	{
		printf( "pTest[%d] : 0x%08X\n",nLen, pTest[ nLen ] );// 先頭アドレスが出力される
	}



	return 0;
}
```

実行結果
```
Array    : 0x011EA090
Array[0] : 0x011EA090
Array[1] : 0x011EA096
Array[2] : 0x011EA09C
Array[3] : 0x011EA0A2
Array[4] : 0x011EA0A8

pTest[0] : 0x44434241
pTest[1] : 0x47460045
pTest[2] : 0x004A4948
pTest[3] : 0x4E4D4C4B
pTest[4] : 0x5150004F

```
`Array`と`Array[0]`は同じ値でアドレスを示しており、
また、`Array[1]`以降も、`6`ずつ増加しており、配列の`WIDTH=6`と等価で、正しくポインタとして機能することがわかる。

しかし、`char**`にキャストした`pTest`を行ポインタのように出力すると、不明な値を示しており、ポインタとして機能しない。

##　検証

`char**`にキャストした`pTest`が何者なのか、固定配列`Array`の中身を変えて検証してみる。

変更部分
```C
BASE_TYPE Array[ HEIGHT ][ WIDTH ] = {
	"01234",
	"56789",
	"01234",
	"56789",
	"01234",

};
```

実行結果（pTestの値のみ)
```
pTest[0] : 0x33323130
pTest[1] : 0x36350034
pTest[2] : 0x00393837
pTest[3] : 0x33323130
pTest[4] : 0x36350034
```
結果として、`pTest`の行ポインタと考えられる値は、`Array`配列の中身と共に変化することがわかる。<br>
さて、ここでお手持ちの
[ASCII文字コード表](http://e-words.jp/p/r-ascii.html) を準備してほしい。
元の配列の０行目 `Array[0] = "ABCDE"`は、アスキーコードで `0x41`, `0x42`, `0x43`, `0x44`, `0x45`, `0x00` (NULL文字)<br>
となる。
このときの、`(char**)`でキャストした`pTest`を確認すると、`pTest[0] = 0x44434241`で、'DCBA'と等しい事がわかる。<br>
逆順に見えるのは数値は左から順に`0bit～31bit`と表記されるので入っている順、残りの`DE\0`に相当する部分は`pTest[1]`の`0bit~15bit`部分にある。結果として、**もとの配列の中身がそのまま格納されている**ということがわかる。<br>

検証用に変更した場合も同様に、
`Array[0] = "01234"`　をアスキーコードで表すと、 `0x30`,  `0x31`,  `0x32`,  `0x33`,  `0x34`, `0x00`となり、
`pTest[0]`と`pTest[1]`に入っていることが確認できる。

![文字列配列](image/arrayConv.png)

## 結論

すごく乱暴な言い方をすると
```
2次元固定配列は、 1次元配列と等価 である。
char [][]　→　char * 
```
## 2次元ポインタ

2次元ポインタ(`char **` : ポインタのポインタ)は、ポインタの配列である。
すなわち、アドレスサイズ(例えば32bit互換なら4バイト)の値を格納する配列と等価なので、
元の `char[5][6]`　を `int[8]` 程度の配列に詰め直した形である

# 対策
データ構造がわかれば、後はそれに合わせて関数の引数を決め直すか、関数の引数に合わせて別の変数に詰め直すかします。

## 関数の引数を変更する



## 関数の引数に合わせて詰め直す

https://qiita.com/raccy/items/bfcb62086c5f027d57b6
http://murakan.cocolog-nifty.com/blog/2011/08/cc-b731.html
https://qiita.com/Hiraku/items/babed27bc1d750c2e12d