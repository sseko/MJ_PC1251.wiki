# PC-1260シリーズのBASICコマンド

## 変数・文字列

### DIM
* ２次元配列が使用できる
* DIM(X,Y)
* X,Yは0から255までの値
* 例

```
10 DIM T(5)
20 DIM U(10,5)
```

### CLEAR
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
* 例

```
100 IF A>B THEN 230
110 IF A$="TEST" THEN 240
```

### 論理演算子
* AND,OR,NOT
* 例

```
100 IF A>B OR C=D THEN 230
```

## 入出力

### AREAD
### CURSOR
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
### NEW
### MEM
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
### CLOAD
* カセットからプログラムをロードする
* 例

```
CLOAD
CLOAD "filename"
```

### CLOAD?
* カセットに保存されたプログラムと本体のプログラムの一致を確認する
* 例

```
CLOAD?
CLOAD? "filename"
```

### CSAVE
* カセットにプログラムを保存する
* 例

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

