# 論理回路

Lesson2.vの解説

## やること

スイッチ入力を論理演算回路(AND, OR)に通した結果をLEDに出力する．

## モジュールのブロック図

![Lesson2_block](https://github.com/khrd/verilogHDL_DE0/blob/picture/picture/lesson2_block.png?raw=true)

## コード解説

モジュール名とモジュールのポートを定義
```v
module Lesson2(sw,led);
```

ポートの入出力定義，swの信号線は7，ledの信号線は4本と定義
```v
	input [6:0] sw;
	output [3:0] led;
```

内部でのみ使用する信号線の定義として，`wire`がある．
部品同士を繋げるときに使用する．
```v
	wire w_and, w_or, w_not, w_xor;
```
