# 『初めてのTypeScript』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan＠oreilly.co.jp](<mailto:japan＠oreilly.co.jp>)までお知らせください。

### 第1刷

|頁                    |誤           |正  |
|:--                   |:--          |:-- |
|5章 P.65 10行目       |報告しもらいたくはありません。 |報告してもらいたくはありません。 |
|8章 P.114 12-14行目      |<pre>class WithProperty {<br>&emsp;&emsp;&emsp;&emsp;myProperty: () => {}<br>}</pre> |<pre>class WithProperty {<br>&emsp;&emsp;&emsp;&emsp;myProperty = () => {}<br>}</pre> |
|8章 P.114 15行目      |`new WithMethod().myProperty === new WithMethod().myProperty; // false` |`new WithProperty().myProperty === new WithProperty().myProperty; // false` |

