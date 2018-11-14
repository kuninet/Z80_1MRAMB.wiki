# Z80 128kB RAM/16k ROM ボード (KZ80_1MSRAM)

## 概要
- [Z80 CPUボード(KZ80-CPUB)](https://github.com/kuninet/Z80_CPUB/wiki)や[SBC8080 CPUルーズキット](https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)と組み合わせて使用できる 128kB SRAM+16k ROMボードです。

## 部品組み付け例
- 部品組み付け例は以下のとおりです。

![組み付け例](img/KZ80-1MSRAM-1.jpg)

## メモリーマップについて
- メモリーマップは以下の通りです。

![メモリーマップ](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/mem-image.png)

|アドレス|説明|
|:--|:--|
|0000h-3FFFh|16kB ROM領域<br>・28C256(32kBx8)の半分をROM領域として使用します。|
|4000h-7FFFh|固定RAM<br>バンク切り替え対象外のRAM領域です|
|8000h-FFFFh|バンクメモリー領域<br>I/O番地 80hへバンク番号を出力して切り替えるバンクRAM領域です。|


## 回路について
- 回路図は[こちら](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/Z80-1MSRAM.pdf)です。

### 

## 組み付けする部品等について

## 参考URL
 
