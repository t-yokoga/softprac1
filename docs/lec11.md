---
title: 第11回 講義：構造体
---

# 第11回　構造体


## 到達目標

- 異なる型の値を構造体へまとめられる．
- `typedef`，メンバ参照，構造体のコピーを使える．
- 値渡しとポインタ渡しを目的に応じて選べる．


## 1　関連するデータをまとめる

### 前回までとのつながり { #environment }

第10回では，ファイルへ保存するデータの個数・順序・意味を決めました．今回は，プログラムの中でも関連するデータをひとまとめにします．例えば学生の名前と点数を別々の配列で管理すると，並べ替えるときに対応を崩すおそれがあります．1人分を構造体として表せば，名前と点数を一緒に扱えます．

実習はWindowsのVisual Studio，C17，`.c`ファイルを使います．同じ`Point`や`Student`の定義を，1つのファイルへ何度も貼り付けないでください．各例は独立したものとして読み，実際のプログラムでは必要な型を`main`より前に1回ずつ定義します．入力はソース中の初期値を使い，動的メモリ確保はまだ使いません．

配列は同じ型の値を並べます．構造体は，座標の`x`と`y`，学生の名前と点数のように，**意味のあるまとまり**を表します．メンバは異なる型でもかまいません．

~~~c
struct point {
    double x;
    double y;
};
struct point p = {1.0, 2.0};
~~~

型の定義の末尾にはセミコロンが必要です．変数`p`のメンバへは `p.x`，`p.y` でアクセスします．`p.x = 3.0;` は`x`だけを変更します．構造体の中に配列や別の構造体も置けます．ただし，自分自身を直接メンバにして無限の大きさにすることはできません．自分と同じ型へのポインタを置く方法は可能です．

### 型の定義と，変数の作成

`struct point`は型の名前で，`point`の部分を構造体タグと呼びます．上の型定義だけでは，座標を保存する変数`p`は作られません．`struct point p;`と書くことで，その型の変数を定義します．この変数を構造体の実体，あるいはインスタンスと呼ぶことがあります．

<figure class="memfig">
<div class="memfig-panels">
<div><p class="memfig-title">型の定義：<code>struct point</code> <small>― データの形を決める</small></p>
<table class="memstrip">
<tr><td class="c ghost">x：double</td><td class="c ghost">y：double</td></tr>
</table></div>
<div><p class="memfig-title">その型の変数 <small>― それぞれ別の保存場所</small></p>
<table class="memstrip">
<tr><td class="c name">p</td><td class="c">x: 1.0</td><td class="c">y: 2.0</td></tr>
<tr><td class="c name">q</td><td class="c">x: 5.0</td><td class="c">y: 8.0</td></tr>
</table></div>
</div>
</figure>

実際の配置には隙間が入る場合がありますが，まずは各メンバに名前が付いた箱として考えます．構造体のメンバ`x`は，単独の変数名`x`ではありません．どの構造体の`x`かを`p.x`や`q.x`で指定します．

型の定義と変数の定義を同時に書くこともできます．ただし学習中は，型と変数を分けて書くと読みやすくなります．

~~~c
struct position {
    double x;
    double y;
} origin;
~~~

これは`struct position`という型を定義し，`origin`という変数も作っています．最後のセミコロンを忘れると，次の行付近に診断が出ることがあります．型名なのか，変数名なのかを確認してください．

### 初期化しないまま使わない

関数の中で`struct point p;`とだけ書いた場合，メンバは自動的に0にはなりません．`p.x`だけに代入して`p.y`を表示するような使い方は避けます．次のように両方を初期化します．

~~~c
struct point p = {1.0, 2.0};
struct point zero = {0};
~~~

最初の例は宣言順に`x=1.0`，`y=2.0`です．`zero`はメンバが0.0で初期化されます．初期化リストで省略したメンバは0に相当する値で初期化されますが，「初期化を何も書かなかったローカル変数」とは違います．パディングを含む全バイトが必ず0になる，という意味でもありません．

## 2　`typedef`で別名を付ける

~~~c
typedef struct {
    double x;
    double y;
} Point;
~~~

これで `Point p;` と書けます．`typedef`は型に**別名**を付ける仕組みです．オブジェクトを作る操作や，メモリを動的に確保する操作ではありません．

### タグ付きとタグなしの書き方

上の例はタグを省略しています．タグも付けたい場合は，次のように書けます．

~~~c
typedef struct point {
    double x;
    double y;
} Point;
~~~

この定義では`struct point`と`Point`が同じ型を表します．先に`struct point`を定義してから，別の行で`typedef struct point Point;`と書くこともできます．どちらか1つの方法を選び，同じ場所で重複して定義しないようにします．

| 名前・表記 | 役割 |
| --- | --- |
| `struct point` | タグ`point`を使った構造体型の名前 |
| `Point` | `typedef`で付けた型の別名 |
| `Point p;`の`p` | その型で作った変数 |
| `p.x`の`x` | メンバ名 |

`typedef`は構造体以外にも使えます．`typedef int JPY;`なら`JPY price = 100;`と書けますが，`JPY`は`int`の別名です．通貨を区別する新しい検査規則が自動的に生まれるわけではなく，`printf`の書式も`int`と同じ`%d`です．

### 指定初期化子でメンバ名を明示する

~~~c
Point a = {.x = 1.0, .y = 2.0};
Point b = {.y = 2.0, .x = 1.0};
Point c = {.x = 3.0};
~~~

ドットでメンバ名を指定する初期化を，指定初期化子と呼びます．`a`と`b`は同じメンバ値を持ちます．指定しているので，初期化リストを宣言順に並べる必要はありません．`c.y`は省略されているため0.0になります．C17で利用できます．C++の初期化規則と混同しないよう，この講義では`.c`ファイルを使います．

メンバが増えたり似た型のメンバが並んだりする場合，名前付きの初期化は取り違えを減らせます．一方，初期化する内容が短く明確なら`{1.0, 2.0}`という書き方も有効です．

### 後からまとめて代入する：複合リテラル

変数を宣言した後に`p = {1.0, 2.0};`とは書けません．波括弧だけの初期化リストは，そのまま代入式の右辺にはならないためです．型名を付けた複合リテラルを使えば，構造体の値として代入できます．

~~~c
Point p = {0};
p = (Point){.x = 1.0, .y = 2.0};
~~~

`(Point){...}`は`Point`型の名前のないオブジェクトを表します．上の例はそこからメンバの値を`p`へ代入します．単に型名を付けずに波括弧を書くのとは違います．本回では代入や値渡しに使い，ブロック内で作った複合リテラルのアドレスを外へ持ち出す使い方はしません．対象の寿命を越えてポインタを使えないことは，第8回と同じです．

## 3　コピーできるもの・できないもの

同じ構造体型なら `Point b = a;` や `b = a;` でメンバの値をコピーできます．配列メンバもその一部としてコピーされます．構造体同士の `a == b` は使えないので，必要なメンバを比較します．

ポインタメンバの場合は**ポインタ値だけ**がコピーされます．指す先のデータは増えません．これを浅いコピーと呼びます．先のデータも複製するには別途領域を用意してコピーする必要があります．第13回では解放の責任とも結び付けます．

| メンバ | 構造体代入の結果 |
| --- | --- |
| `int score` | 整数値がコピーされる |
| `char name[16]` | 16個の配列要素がコピーされる |
| `char *name` | ポインタがコピーされ，同じ先を指す |

### 配列そのものと，配列を持つ構造体

通常の配列では，`int b[3] = a;`や，宣言後の`b = a;`で配列全体をコピーすることはできません．一方，次の型は構造体なので代入できます．

~~~c
typedef struct {
    int values[3];
} Triple;
Triple a = {{1, 2, 3}};
Triple b = a;
b.values[0] = 100;
~~~

<figure class="memfig">
<div class="memfig-panels">
<div><p class="memfig-title">代入直後</p>
<table class="memstrip">
<tr><td class="c name">a</td><td class="c">1</td><td class="c">2</td><td class="c">3</td></tr>
<tr><td class="c name">b</td><td class="c">1</td><td class="c">2</td><td class="c">3</td></tr>
</table></div>
<div><p class="memfig-title"><code>b.values[0]</code>を変更した後</p>
<table class="memstrip">
<tr><td class="c name">a</td><td class="c">1</td><td class="c">2</td><td class="c">3</td></tr>
<tr><td class="c name">b</td><td class="c hl">100</td><td class="c">2</td><td class="c">3</td></tr>
</table></div>
</div>
</figure>

`a`と`b`はそれぞれ自分の配列を持ちます．構造体の代入という規則により配列メンバの値もコピーされるのであって，配列変数に対する代入が一般に可能になったわけではありません．`b.values`自体を別の配列で置き換えることはできません．要素を代入するか，構造体全体を代入します．

### 配列の文字列とポインタの文字列

~~~c
typedef struct { char text[7]; } TextArray;
typedef struct { char *text; } TextPointer;
~~~

`TextArray`は最大6バイトの文字列と終端を内部に持てます．`TextPointer`は文字列本体を持たず，別の場所にある`char`を指します．この2つでは，構造体の外にあるものが違います．

<figure class="memfig">
<div class="memfig-block">
<p class="memfig-title">配列メンバをコピー</p>
<table class="memstrip">
<tr><td class="c name">a1</td><td class="c">h</td><td class="c">o</td><td class="c">g</td><td class="c">e</td><td class="c nul">\0</td><td class="c nul">\0</td><td class="c nul">\0</td><td class="lab l">自分の文字配列</td></tr>
<tr><td class="c name">a2</td><td class="c">h</td><td class="c">o</td><td class="c">g</td><td class="c">e</td><td class="c nul">\0</td><td class="c nul">\0</td><td class="c nul">\0</td><td class="lab l">自分の文字配列</td></tr>
</table>
</div>
<div class="memfig-block">
<p class="memfig-title">ポインタメンバをコピー</p>
<div class="flowfig" style="grid-template-columns:auto auto auto auto">
  <div class="memfig-head" style="grid-row:1;grid-column:1">構造体のメンバ</div>
  <div class="memfig-head" style="grid-row:1;grid-column:4;justify-self:start">buffer（構造体の外の配列）</div>
  <div class="memfig-ptr" style="grid-row:2;grid-column:1;min-height:2.4em;margin:0;min-width:7.2em">p1.text</div>
  <div class="memfig-ptr" style="grid-row:3;grid-column:1;min-height:2.4em;margin:0;min-width:7.2em">p2.text</div>
  <div class="fmerge"style="grid-row:2 / span 2;grid-column:2;margin-left:calc(-.875em - 1.5px);min-width:1.4em"></div>
  <div class="fh" style="grid-row:2 / span 2;grid-column:3;min-width:2em"></div>
  <div style="grid-row:2 / span 2;grid-column:4;justify-self:start"><div class="memfig-cells"><span>h</span><span>o</span><span>g</span><span>e</span><span class="nul">\0</span></div></div>
</div>
</div>
</figure>

配列版で`a1`だけを書き換えると`a2`は変わりません．ポインタ版で共有する`buffer`を書き換えると，`p1.text`からも`p2.text`からも変更が見えます．ただし`p1.text`そのものを別の配列へ向けても，`p2.text`の値は変わりません．「ポインタの先の変更」と「ポインタ値の変更」を区別してください．

### リテラルを指す場合と寿命

変更しない文字列リテラルを参照するなら，メンバを`const char *text`にします．その構造体をコピーしても，文字列リテラルは書き換え可能にはなりません．`const`を外したりキャストしたりして書き込む実験は行いません．

関数内の`char`配列を指すポインタを構造体に入れ，その構造体を返した場合，返す構造体自体は値としてコピーできます．しかし，指していたローカル配列は関数終了時に寿命が終わるため，返されたポインタを使えません．配列を構造体の内部に持たせて値として返す場合とは違います．

本回のポインタメンバは，`main`など呼び出し元で用意した配列を借りて使います．構造体が配列を自動で確保・複製・解放するわけではありません．第13回では，動的に確保したデータを誰が解放するかも明示します．

### 等しさは，意味のあるメンバで判定する

`Point`の`a`と`b`が同じ座標か調べるなら，必要な条件は`a.x == b.x && a.y == b.y`です．構造体同士の`==`や`!=`は使えません．数値演算で得た`double`を比較する場合には，第3回で扱った丸め誤差と許容誤差の考え方も必要です．

`Student`なら，名前と点数の両方を等しさの条件にするのか，名前だけで検索したいのかによって処理が変わります．文字列は`strcmp`で内容を比較します．構造体を定義しても，「どのメンバが同じなら同じ学生か」という仕様までは決まりません．

## 4　関数に渡す・関数から返す

構造体は値として引数に渡し，戻り値として返せます．`Point moved(Point p, ...)` の`p`はコピーなので，関数内で`p`を変更しても呼び出し元は変わりません．戻り値を受け取って使います．

呼び出し元を直接変更するなら `void move_in_place(Point *p, ...)` とします．`p->x` は `(*p).x` と同じ意味です．読み取りだけなら `const Point *p` として，関数の意図を示せます．

### 値渡しで2つの点を足す

~~~c
Point add_point(Point a, Point b)
{
    a.x += b.x;
    a.y += b.y;
    return a;
}
~~~

呼び出し元で`a=(10, 2)`，`b=(3, 5)`なら，結果は(13, 7)です．関数内の`a`はコピーなので，元の`a`は(10, 2)のままです．戻り値は構造体の値なので，`Point result = add_point(a, b);`と受け取れます．本回の座標は有限な−1000〜1000程度の値を使い，計算結果も十分に範囲内に収めます．

関数内のローカルな`Point`を値として`return`すること自体は問題ありません．呼び出し元が受け取る値があるからです．そのローカル変数のアドレスを返すこととは区別します．また，`add_point(a, b);`と呼ぶだけで戻り値を保存しなければ，呼び出し元の座標は変わりません．

### ポインタでメンバを操作する

~~~c
Point point = {3.0, 10.0};
Point *q = &point;
q->x = 5.0;
~~~

`point.x`は5.0になります．`q`は`Point`へのポインタで，`q->x`はその先の`Point`の`x`です．`*q.x`は`*(q.x)`として解釈されるため，`Point`へのポインタ`q`には使えません．間接参照してからドットを使うなら，`(*q).x`という括弧が必要です．

| 対象 | 正しい表記 | 意味 |
| --- | --- | --- |
| `Point point` | `point.x` | 変数のメンバ |
| `Point *q` | `q->x` | ポインタの先のメンバ |
| `Point *q` | `(*q).x` | 上と同じ |
| `Point points[3]` | `points[i].x` | 配列の`i`番目のメンバ |
| `Point *q = points` | `q[i].x` | 同じ配列要素のメンバ |

ポインタは有効な`Point`を指している必要があります．`NULL`や寿命の終わった対象へ->を使うことはできません．->という表記が対象の存在を保証するわけではありません．

### 値渡しとポインタ渡しを選ぶ

| 目的 | 関数の形の例 | 呼び出し元への影響 |
| --- | --- | --- |
| 小さな構造体から計算結果を作る | `Point moved(Point p, ...)` | 元の構造体は変更しない |
| 構造体を直接更新する | `void move_in_place(Point *p, ...)` | メンバを書き換えられる |
| 構造体を読み取る | `void print_point(const Point *p)` | この経路では直接のメンバを書き換えない |

ポインタを渡す場合も，ポインタの値そのものはコピーされます．そのコピーが同じ構造体を指しているので，先のメンバを変更できます．Cに特別な「参照渡し」の構文があるということではありません．

例えば`double values[1000]`を内部に持つ大きな構造体は，値として渡すと意味としては配列を含む構造体のコピーになります．実際のコピー命令や費用は最適化や呼び出し規則にも左右されるので，必ず遅いとは断定できません．読み取りだけなら`const`付きのポインタを使う選択肢があります．一方，小さな`Point`の値渡しは処理の意図を表しやすい書き方です．

`const`付きポインタも，構造体の外のデータまで一律に読み取り専用にするものではありません．`char *`をメンバに持つ構造体では，そのメンバが指す変更可能な文字配列は別の対象です．文字まで変更させない設計なら，メンバ側の型も`const char *`とすることを考えます．

## 5　例：座標の移動と名前のコピー

~~~c title="structs.c" linenums="1"
--8<-- "sample/11/structs.c"
~~~

[`structs.c`](sample/11/structs.c){ download }

~~~text
a=(1.0, 2.0) b=(4.0, 1.0)
a=(4.0, 1.0)
Aki Mki
~~~

名前の例では`t`の配列だけを変更しているため，`s`の名前は変わりません．

### 実行前後を表で追う

| 処理 | `a` | `b` | 注目すること |
| --- | --- | --- | --- |
| `a`の初期化 | (1, 2) | まだない | 2つのメンバを初期化 |
| `b = moved(a, 3,` −1)に相当する初期化 | (1, 2) | (4, 1) | `a`のコピーを変更して返す |
| `move_in_place(&a, 3,` −1) | (4, 1) | (4, 1) | `a`そのものを変更 |

最後には`a`と`b`のメンバ値が一致しますが，同じ変数になったわけではありません．その後に`b.x`だけ変更しても`a.x`は変わりません．値が同じであることと，保存場所が同じであることは別です．

名前の例でも同様です．`t`は`s`からコピーした別の`Student`で，`t.name[0]`だけを`'A'`から`'M'`へ変更しています．これは学生名を置換する一般的な関数ではなく，内部配列の独立性を観察する例です．

## 6　構造体配列とサイズ

`Student class_list[3] = {{"Aki", 80}, {"Ren", 70}, {"Mio", 90}};` とすれば，`class_list[i].score` で各点数を扱えます．配列の境界と文字列の容量，両方に注意が必要です．

構造体にはアラインメントを満たすための**パディング（隙間）**が入ることがあります．`sizeof`がメンバのサイズの合計と等しいとは限りません．`memcmp`で構造体を丸ごと比べる方法は，意味のあるメンバ比較の代わりにはなりません．また，メモリ全体を`fwrite`するだけでは環境に依存しない保存形式になりません．

### 「構造体の配列」と「配列メンバ」

<figure class="memfig">
<p class="memfig-title"><code>Student class_list[3]</code></p>
<table class="memstrip">
<tr><td class="lab r">[0]</td><td class="c" style="min-width:10em">name[16]</td><td class="c">score</td></tr>
<tr><td class="lab r">[1]</td><td class="c" style="min-width:10em">name[16]</td><td class="c">score</td></tr>
<tr><td class="lab r">[2]</td><td class="c" style="min-width:10em">name[16]</td><td class="c">score</td></tr>
</table>
<figcaption>配列の各要素が，<code>name</code>と<code>score</code>を持つ1つの構造体です．</figcaption>
</figure>

`class_list`は`Student`が3個の配列です．1個の`Student`の中に`name`という16個の`char`の配列があります．`class_list[1].name[0]`は，2人目の名前の先頭文字です．外側の人数の範囲と，内側の名前の容量の両方を確認します．

構造体配列も，関数へ渡すと先頭要素へのポインタとして扱われます．仮引数`const Student a[]`は`const Student *a`と同じ意味です．`Student`を1個値渡しするとコピーされる一方，`Student`配列を引数へ渡しても配列全体は自動ではコピーされません．

固定長なら`enum { COUNT = 3 };`を用いて`Student a[COUNT]`と書けます．`Student a[] = {...};`の要素数を初期化リストから決める書き方も固定長です．実行時の変数`n`による可変長配列は，このVisual Studio向けの資料では使いません．

### 配置を`offsetof`で観察する

例えば`char`，`int`，`char`を持つ構造体では，整数を適切な境界へ置くために隙間が生じることがあります．メンバが何バイト目から始まるかは，`stddef.h`の`offsetof`で調べられます．戻り値は`size_t`なので`%zu`で表示します．

~~~c
typedef struct {
    char tag;
    int count;
    char flag;
} Record;
~~~

通常のVisual Studio x64の既定設定で，`int`が4バイトなら，`tag`が0，`count`が4，`flag`が8バイト目，全体が12バイトという配置になります．これは環境依存の観察例で，すべてのC処理系での固定仕様ではありません．パディングを削る設定をこの課題のために変更する必要はありません．

<figure class="memfig">
<p class="memfig-title">一例：<code>Record</code> 1個</p>
<table class="memstrip">
<tr><td class="lab" style="min-width:2.2em">0</td><td class="lab" style="min-width:2.2em">1</td><td class="lab" style="min-width:2.2em">2</td><td class="lab" style="min-width:2.2em">3</td><td class="lab" style="min-width:2.2em">4</td><td class="lab" style="min-width:2.2em">5</td><td class="lab" style="min-width:2.2em">6</td><td class="lab" style="min-width:2.2em">7</td><td class="lab" style="min-width:2.2em">8</td><td class="lab" style="min-width:2.2em">9</td><td class="lab" style="min-width:2.2em">10</td><td class="lab" style="min-width:2.2em">11</td></tr>
<tr><td class="c hl">tag</td><td class="c pad" colspan="3">隙間</td><td class="c" colspan="4">count</td><td class="c hl">flag</td><td class="c pad" colspan="3">隙間</td></tr>
<tr><td class="brace" colspan="12"><span></span>合計12バイト</td></tr>
</table>
<figcaption>上の数字はメンバの先頭からのバイト位置です．<code>tag</code>は0，<code>count</code>は4，<code>flag</code>は8バイト目から始まります．</figcaption>
</figure>

`offsetof`はメンバの位置を調べるためのマクロです．異なるメンバのアドレスを適当なポインタ型へ変換して引き算するのではなく，標準の仕組みを使います．[offsetofの仕様](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/offsetof-macro?view=msvc-170)と[Microsoftのx64配置規則](https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions)も参照できます．

## 7　入れ子の構造体と長方形

`Point`を2個と名前を持つ構造体を定義します．この節では座標の下限を`lower`，上限を`upper`と呼びます．名前は最大20バイトと終端です．

~~~c
enum { MAX_NAME = 20 };
typedef struct {
    Point lower;
    Point upper;
    char name[MAX_NAME + 1];
} Rect;

Rect r = {
    .lower = {.x = 1.0, .y = 1.0},
    .upper = {.x = 3.0, .y = 4.0},
    .name = "sample"
};
~~~

`r.lower.x`は`r`の`lower`という`Point`の`x`です．`Rect *q = &r;`なら`q->lower.x`で同じ値を参照します．最初に->で`Rect`の先へ進み，`lower`はポインタではなく`Point`本体なので，次はドットを使います．

| 式 | この例での値 |
| --- | ---: |
| `r.lower.x` | 1.0 |
| `(r.lower).x` | 1.0 |
| `q->lower.x` | 1.0 |
| `(q->lower).x` | 1.0 |

本回の配列メンバは幅を明示した固定長です．名前を普通の文字配列として保持したいのに，幅を省略してよいとは考えません．Cには末尾の配列について特別な使い方もありますが，それは別のメモリ管理を必要とするため本回では扱いません．

### 点が範囲に入るか判定する

長方形の下限を含み，上限を含まない範囲として，次の条件を採用します．

~~~c
int contains(Point p, Rect r)
{
    return p.x >= r.lower.x && p.x < r.upper.x &&
           p.y >= r.lower.y && p.y < r.upper.y;
}
~~~

`lower=(1, 1)`，`upper=(3, 4)`なら，(2, 2)は含み，(1, 1)も含みます．(3, 2)や(2, 4)は含みません．このように一方だけを含む区間を半開区間と呼びます．隣り合う領域の境界を両方に数えない設計に使えます．すべての図形判定で必ずこの規則を使うわけではなく，課題の仕様として明示しています．

幅または高さが0なら，この条件では含まれる点はありません．面積0の線や点まで含めたいなら別の仕様が必要です．また，画面座標では`y`が下へ増える場合もありますが，ここでは見た目の上下ではなく，数値の下限・上限で考えます．

### 2点の順番をそろえる

`lower`と`upper`に逆向きの2点が入っていても扱いたい場合は，`x`と`y`それぞれの小さい方を`lower`へ，大きい方を`upper`へ置きます．2点を丸ごと交換するだけでは，(1, 4)と(3, 1)のような交差した組合せを直せません．

~~~c
Rect normalized(Rect r)
{
    Rect result = r;
    if (r.lower.x > r.upper.x) {
        result.lower.x = r.upper.x;
        result.upper.x = r.lower.x;
    }
    if (r.lower.y > r.upper.y) {
        result.lower.y = r.upper.y;
        result.upper.y = r.lower.y;
    }
    return result;
}
~~~

最初に`result=r`としているので，名前も含めて全メンバが引き継がれます．未初期化の`Rect`を用意して座標だけ埋め，名前を未設定のまま返すことはしません．`r`を値渡ししているので，元の長方形は変わりません．`Rect standard = normalized(r);`と受け取り，`contains(p, standard)`で判定します．

この例はすべての座標が有限値であることを前提とします．`NaN`の比較などを含む汎用的な図形ライブラリではありません．構造体によって関数の引数と結果を1つの意味のあるまとまりにできる点を学びましょう．


## 確認問題

1. `typedef`で新たな変数は作られるか．
2. `p.x`と`p->x`はどのように使い分けるか．
3. 配列メンバとポインタメンバのコピーは何が違うか．

[演習へ](ex11.md){ .md-button .md-button--primary }
[全体の目次](index.md)
