# DE0開発ボードについて

DE0にはPROGモードとRUNモードの2種類のプログラムモードがある．

![DE0](https://github.com/khrd/verilogHDL_DE0/blob/picture/picture/lesson0_prog_sw.png)

## RUNモード

プログラムは内部RAMに格納される．電源を切ると揮発してしまうが，高速に書き込むことができデバックがしやすい．

## PROGモード

プログラムは不揮発メモリに書き込まれ，電源投入時にEPCS4(シリアルコンフィグレーションデバイス)からロードされる．

> EPCS (シリアル・コンフィギュレーション・デバイス）
> 1M ビットから128Mビットで構成された記憶デバイス．
> [アルティマの参考文献](http://www.altima.jp/products/devices/config/)

# Lesson0 Verilog入門
## Verilog HDLのプログラム構造

Verilog HDLはプログラムをモジュールごとに作成する．
例えば，以下のコードは
```v
module HexCounter(clk, Q);
    input clk;
    output [3:0] Q;
    // 回路記述は省略
endmodule
```
ブロック図で表すと下図のようになり，
![block](https://github.com/khrd/verilogHDL_DE0/blob/picture/picture/lesson0_block.png)

これらのブロック図が組み合わさることでプログラムを構成することができる．

モジュール宣言の一般形は下図の通り．
```
module モジュール名 (ポートのリスト);
    ポート宣言; //input,outputとか
    回路記述;  //assignとか
endmodule
```