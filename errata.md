# 『初めてのTypeScript』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan＠oreilly.co.jp](<mailto:japan＠oreilly.co.jp>)までお知らせください。

### 第1刷

|頁                    |誤           |正  |
|:--                   |:--          |:-- |
|5章 P.65 10行目       |報告しもらいたくはありません。 |報告してもらいたくはありません。 |
|5章 P.73 20行目       |`void`は`undefined`とは異なることに注意してください。`undefined`は関数から返されるリテラル値ですが、`void`は、関数の戻り値が無視されることを意味します。 |`void`型は`undefined`型とは異なることに注意してください。`undefined`型はリテラル値`undefined`を示しますが、`void`型は、関数の戻り値が無視されることを意味します。 |
|8章 P.114 12-14行目   |<pre>class WithProperty {<br>&emsp;&emsp;&emsp;&emsp;myProperty: () => {}<br>}</pre> |<pre>class WithProperty {<br>&emsp;&emsp;&emsp;&emsp;myProperty = () => {}<br>}</pre> |
|8章 P.114 15行目      |`new WithMethod().myProperty === new WithMethod().myProperty; // false` |`new WithProperty().myProperty === new WithProperty().myProperty; // false` |

<!--
### 第2刷まで
### 第3刷まで

|頁                 |誤  |正  |
|:--                |:-- |:-- |
|ステップ★ P.★ L.★ |★ |★ |
|9章 P.277 L.10   |`EPOCH=(date +%s)$` |`EPOCH=$(date +%s)` |
 -->
