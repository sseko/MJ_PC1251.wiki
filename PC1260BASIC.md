# PC-1260シリーズのBASICコマンド

## 変数・文字列

### DIM
* ２次元配列が使用できます
* DIM(X,Y)
* X,Yは0から255までの値

```
10 DIM T(5)
20 DIM U(10,5)
```

### CLEAR
* プログラム内で使われる変数をすべて 0 に、文字変数はすべて null にします
* 以下の場合、Aは0に、c()は解放されます

```
10 A=5:DIM C(5)
20 CLEAR
```
従って以下が望ましい

```
10 CLEAR
20 A=5:DIM C(5)
```

### ASC
### CHR$
### LEFT$
### LEN
### MID$
### RIGHT$
### STR$
### VAL

## 演算子

### 比較演算子
* '>' 左辺が右辺より大きい
* '>=' 左辺が右辺以上
* '<' 右辺が左辺より大きい
* '<=' 右辺が左辺以上
* '=' 左辺と右辺が等しい（Cなどの == と同じ)
* '<>' 左辺と右辺が不一致（Cなどの != と同じ）

```
100 IF A>B THEN 230
110 IF A$="TEST" THEN 240
```

### 論理演算子
* AND,OR,NOT

```
100 IF A>B OR C=D THEN 230
```

## 入出力

### CURSOR
* スクリーン上の表示位置を指定します。
* ２行表示の対応する位置は以下の通り

<img width="800" alt="cursol2" src="https://github.com/user-attachments/assets/9e1b82aa-17ab-4199-b134-c29d061e6e98" />

```
10 CURSOR 4 :PRINT "A"
20 CURSOR 22:PRINT "FG"
30 CURSOR 12:PRINT "BCDE"
40 CURSOR 34:PRINT "HJKL"
```

* 以下のようにするとメッセージと入力を組み合わせることができます

```
10 WAIT 0
20 PRINT "COST____VOLUME__PRICE"
30 CURSOR 24:INPUT A
40 CURSOR 31:INPUT B
50 C=A*B
60 CURSOR 38:PRINT C
70 WAIT:PRINT
80 END
```

### DATA / READ
* DATAはREADで読み込むデータを指定します
* READはDATAを変数に読み込みます
* 通常はFOR NEXT を使って連続的に読み込ませます。
* 以下を実行すると、B(0)=10, B(1)=20, B(2)=30, B(3)=40, B(4)=50, B(5)=60, B(6)=70, B(7)=80, B(8)=90, B(9)=100 となります

```
10 DIM B(10)
20 WAIT 128
30 FOR I=0 to 9
40 READ B(I)
50 NEXT I
60 DATA 10,20,30,40,50
70 DATA 60,70,80,90,100
80 END
```

### INPUT
* 入力をうながし文字列または数値を入力します
* 入力用のメッセージを表示することができます
* バリエーションは以下の通りです

```
10 INPUT A
20 INPUT B$
30 INPUT "C=";C
40 INPUT "D=",D
50 INPUT "X=?";X,"Y=?";Y
```

### LPRINT
### PAUSE
### PRINT
### RESTORE
### USING
### WAIT
### INKEY$

### CLS
* 画面を消去します

```
10 PRINT "TEST"
20 CLS
30 PRINT "HELLO"
```

## 制御系

### END
* プログラムを終了します
* プログラムを分割して部分的に実行する場合に便利です。

```
10 "LBLA":PRINT "A"
20 END
30 "LBLB":PRINT "B"
40 END
```

### FOR ... TO ... STEP / NEXT
* 繰り返しのスタート値、終了値、増減値を指定します。
* NEXTまでの間を指定された条件で繰り返します。
* 入れ子にすることが可能です。

```
10 FOR I=1 TO 5 STEP 1
20 PRINT I
30 NEXT I
```
```
10 FOR I=10 TO 0 STEP -1
20 PRINT I
30 NEXT I
```

### GOTO
* 行番号または指定されたラベルにジャンプします。

```
100 GOTO 110
110 GOTO "LBL1"
120 "LBL1":PRINT"LBL1"
```

### GOSUB
* 行番号または指定されたラベルのサブルーチンにジャンプします。
* メインプログラムとサブルーチンの間にはENDを入れるのが望ましい。（入れないとそのままサブルーチンに入ってしまいます）

```
10 GOSUB 100
20 GOSUB "LBL1"
30 END
40 PRINT "A"
50 RETURN
60 "LBL1":PRINT "B"
70 RETURN
```

### IF ... THEN
* IFに続く条件が真の場合にTHENを実行します。

```
10 INPUT "CONTINUE?";A$
20 IF A$="YES" THEN GOTO 10
30 IF A$="NO" THEN GOTO 60
40 PRINT "YES OR NO, PLEASE"
50 GOTO 10
60 END
```

### ON ... GOSUB
### ON ... GOTO
### RETURN
### STOP

## 関数

### BEEP
* Beep音を鳴らします

```
10 A=5
20 BEEP 3
30 BEEP A
```

### PASS
### REM
### RANDOM
### ABS
### ACS
### ASN
### ATN
### COS
### DEG
### DMS
### EXP
### INT
### LN
### LOG
### RND
### SGN
### SIN
### SQR
### TAN

## コマンド
* コマンドはプログラム内ではなくプログラムを制御するなどプログラム外部から入力するコマンドです

### RUN
* プログラムを実行します
* 指定した行番号や指定したラベルから実行することができます

```
RUN 100
RUN "LBL1"
```

### NEW
* プログラムをすべて消去します

### MEM
* メモリーの残量を表示します

### RADIAN

### LIST
* 指定された行番号またはラベルのリストを表示します

```
LIST 100
100 PRINT"A"

LIST "LBL1"
120 "LBL1":PRINT A
```

### LLIST
* 指定された行番号またはラベルのリストをプリンターの出力します

```
LLIST 100
100 PRINT"A"

LLIST "LBL1"
120 "LBL1":PRINT A
```

### CLOAD
* カセットからプログラムをロードする

```
CLOAD
CLOAD "filename"
```

### CLOAD?
* カセットに保存されたプログラムと本体のプログラムの一致を確認する

```
CLOAD?
CLOAD? "filename"
```

### CSAVE
* カセットにプログラムを保存する

```
CSAVE
CSAVE "filename"
CSAVE "password"
CSAVE "filename","password"
```

### MERGE
* カセットテープのプログラムを結合します
* あまり使わないので説明は省略します

### PRINT#
* カセットテープにデータを書き出します
* あまり使わないので説明は省略します

### INPUT#
* カセットテープにデータからデータを読み込みます
* あまり使わないので説明は省略します

### CHAIN
* カセットテープのプログラムをつなげます
* あまり使わないので説明は省略します


