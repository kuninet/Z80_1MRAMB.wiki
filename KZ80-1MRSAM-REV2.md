# Z80 128kB RAM/16k ROM ボード (KZ80_1MSRAM)

## 概要
- [Z80 CPUボード(KZ80-CPUB)](https://github.com/kuninet/Z80_CPUB/wiki)や[SBC8080 CPUルーズキット](https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)と組み合わせて使用できる 128kB SRAM+16k ROMボードです。

## 部品組み付け例
- REV2基板の組み付け例は以下のとおりです。

![組み付け例](img/KZ80-1MSRAM-1.jpg)

## メモリーマップについて
- メモリーマップは以下の通りです。
  - 通常はZ80等のスタックポインタを最上位アドレス付近(FFFFh番地)に設定することが多いと思いますが、本ボードでは8000h-FFFFhをバンク切り替えRAM領域としているため、スタックポインタは固定RAM領域の7FFFhあたりに設定してください。

![メモリーマップ](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/mem-image.png)

|アドレス|説明|
|:--|:--|
|0000h-3FFFh|16kB ROM領域<br>・28C256(32kBx8)の半分をROM領域として使用します。|
|4000h-7FFFh|固定RAM<br>バンク切り替え対象外のRAM領域です|
|8000h-FFFFh|バンクメモリー領域<br>I/O番地 80hへバンク番号を出力して切り替えるバンクRAM領域です。(REV2基板ではジャンパで00h、40h、80h、C0hへ設定可能です)|

- REV1基板ではバンク番号00は無視。REV2基板ではバンク番号を00に設定すると64k FullRAMになります。

## 回路について
- REV2基板の回路図は[こちら](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/Z80-1MSRAM-REV2.pdf)または[リリース2.1](https://github.com/kuninet/Z80_1MRAMB/releases/tag/2.1)のzipファイルをご覧ください。

![回路図](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/Z80-1MSRAM-REV2.jpg)

- 最新の回路図(試作中)は[こちら](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/Z80-1MSRAM.pdf)です。

![回路図](https://github.com/kuninet/Z80_1MRAMB/blob/master/image/Z80-1MSRAM.jpg)

### SBC8080バスとの接続
- SBC8080バスとの接続は、アドレスバス(A0〜A14)、データバス(D0〜D7)、#MEMR/#MEMW(メモリー読み/書き)信号線をROM/RAMと直結しています。
  - 128kB RAMのアドレスバスA15、A16の2本の信号線のコントロールは「バンク切り替え」の項で詳しく記述します。

### ROMとRAMの切り替えについて
- ROMとRAMの切り替えは74HC139のBユニットを使ってアドレスバスA15=0、A14=0をデコードしたものを使用しています。(アドレス0000h〜3FFFFhの場合に"L"レベル)
  - 上記のデコードした信号を、ROMの#CS(負論理)へ、RAMはCS2(正論理)端子へつないでいます。

### バンク切り替えについて
- バンク切り替えのためI/O番地 のデコードは74HC139のAユニットを使ってアドレスバスA7、A6の信号線をデコードしています。
  - REV1基板では80h固定です。
  - REV2基板ではジャンパで00h、40h、80h、C0hへ設定可能です。

### REV1基板のバンクレジスタ
- 上記アドレスをデコードしたものとSBC8080バスの#IOW(I/O書き込み)の信号線をNORゲート(74HC02)であわせて8ビットラッチ(74HC573)のラッチイネーブル端子(LE)へ入れています。
  - 8ビットラッチ(74HC573)にはデータバス(D0〜D7)をつないでいますので、CPUのOUT命令で80h番地へ出力したデータ(バンク番号)を保持します。
  - 8ビットラッチ(74HC573)の出力側はQ0,Q1(2ビット分)のみ使用してバンク番号保持レジスタとして使用しています。

### REV2基板のバンクレジスタ
- 上記アドレスをデコードしたものとSBC8080バスの#IOW(I/O書き込み)の信号線をNORゲート(74HC02)であわせて2つのDフリップフロップ(74HC74)のCK端子へ入れています。電源投入時のRESETパルスによりフリップフロップの初期値を設定しています。(バンク1に初期設定)
  - Dフリップフロップ(74HC74)にはデータバス(D0、D1)をつないでいますので、CPUのOUT命令で出力したデータ(バンク番号)を保持します。
  - Dフリップフロップ(74HC74)の出力側は1Q,2Q(2ビット分)のみ使用してバンク番号保持レジスタとして使用しています。

### 128kB SRAMのコントロールについて
- 2ビット分のバンク番号ビット分のバンク番号信号を使って128kB SRAMのアドレスバスA16、A15をコントロールしています。ただし、バンク番号0(ゼロ)を指定された場合はバンク1へと読み替えるようにゲートIC(74HC00、74HC04)を組んでいます。
  - REV2基板ではバンク番号0(ゼロ)に設定すると常に128kSRAMが選択されるようになり 64kB フルRAM構成になります。(将来CP/Mを動かしてみたい)

## 組み付けする部品等について
- 部品表は[こちら](https://github.com/kuninet/Z80_1MRAMB/blob/master/KiCAD/Z80-1MSRAM.ods)をご覧ください。OpenOfficeのCalc等で開けるファイルとなっています。
  - https://github.com/kuninet/Z80_1MRAMB/blob/master/KiCAD/Z80-1MSRAM.ods
- 128kB SRAMはHM628128同等品を使用してください。
  - 秋月電子で販売されている SOPタイプの128kB SRAMをDIP変換して使用するなどの場合、ピンアサインが異なるタイプもあるようですのでご注意ください。
- ROMはEEPROM 28C256タイプのうち16kBを使用します。ROM書き込みの際16kBを超えた部分はアクセスできませんのでご注意ください。
- ロジックICは74HCタイプを使用してください。
- バンク番号表示LEDは色を変える(青+赤にするなど)と状況確認がわかりやすくなると思います。

## 機械語モニターなどのプログラムについて
### SBC8080データパックのモニター+TinyBASIC
- [SBC8080データパック](http://www.amy.hi-ho.ne.jp/officetetsu/storage/sbc8080_datapack.zip)付属の機械語モニター+TinyBASICをそのまま使用するとバンク切り替えの際にスタック情報がとんで暴走します。本プロジェクト中にスタックポインタ等を固定RAM領域へ変更したソース/ROM焼き用のインテルHEXファイルを添付しました。お使いください。

- https://github.com/kuninet/Z80_1MRAMB/tree/master/MON-TB

## 参考URL
- [SBC8080バスにつながる128kBメモリーボード(1)](https://kuninet.wordpress.com/2018/08/11/sbc8080バスにつながる128kbメモリーボード1/)
- [SBC8080バスにつながる128kBメモリーボード(2)](https://kuninet.wordpress.com/2018/08/12/sbc8080バスにつながる128kbメモリーボード2/)
- [SBC8080バスにつながる128kBメモリーボード(3)](https://kuninet.wordpress.com/2018/08/13/sbc8080バスにつながる128kbメモリーボード3/)
  - 【注意】上記のBLOGの試作記事ではI/Oアドレスを40hにしていますが、当基板では80hへ変更しています。
  
- [KZ80-1MSRAM Rev.1 リリース0.9](https://kuninet.wordpress.com/2018/10/21/kz80-1msram-rev-1-%e3%83%aa%e3%83%aa%e3%83%bc%e3%82%b90-9/)

