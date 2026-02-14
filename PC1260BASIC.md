# PC-1260シリーズのBASICコマンド

## 変数・文字列

### DIM
* ２次元配列が使用できる
* DIM(X,Y)
* X,Yは0から255までの値

```
10 DIM T(5)
20 DIM U(10,5)
```

### CLEAR
* プログラム内で使われる変数をすべて 0 に、文字変数はすべて null にする
* 以下の場合、Aは0に、c()は解放される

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

* 以下のようにするとメッセージの中で入力ができます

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

### DATA
### INPUT
### LPRINT
### PAUSE
### PRINT
### READ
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
### FOR ... TO ... STEP

### GOTO
* 行番号または指定されたラベルにジャンプします。

```
100 GOTO 110
110 GOTO "LBL1"
120 "LBL1":PRINT"LBL1"
```

### GOSUB
### IF ... THEN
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

### PRINT#

### INPUT#

### CHAIN

## 

