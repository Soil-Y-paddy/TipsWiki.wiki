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