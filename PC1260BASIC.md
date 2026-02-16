# PC-1260シリーズのBASICコマンド

## 変数・文字列

### DIM
* ２次元配列が使用できます
* DIM(X,Y)
* X,Yは0から255までの値が使えます
* 最初にDIM(3)などで設定したときに変数は0またはnullで初期化されます
* 文字列で使った場合、DIM B$(3)*12 とした場合は12文字の文字列が3つ定義されます
* B$(0)="12文字", B$(1)="12文字", B$(2)="12文字"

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
* 文字をASCIIコードに変換します
* 例えば ASC "A" は 65 になります

### CHR$
* ASCIIコードを文字に変換します
* 例えば CHR$ 65 は "A"になります

### LEFT$
* 文字列の左側から指定された文字数だけ抽出します
* 例えば LEFT$("ABCDEF",2) は "AB"になります

### LEN
* 文字列の文字数をカウントします
* 例えば LEN "ABCDEF" は 6 になります

### MID$
* 文字列の指定された文字から指定された数だけ抽出します
* 例えば MID$("ABCDEF",2,3) は "BCD"になります

### RIGHT$
* 文字列の右側から指定された文字数だけ抽出します
* 例えば RIGHT$("ABCDEF",3) は "DFE"になります

### STR$
* 数値を文字列に変換します
* 例えば STR$ 1.59 は "1.59"になります

### VAL
* 文字列を数値に変換します
* 例えば VAL "1.59" は 1.59になります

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

### RESTORE
* DATA / READ は最初から順に読み込みますがこのRESTOREで順番を変えることができます
* 引数に何も指定しない場合は最初から読み込みます
* 引数に行番号を指定するとその行番号から順に読み込みます

```
10 DIM B(10)
20 WAIT 32
30 FOR I=1 TO 10
40 RESTORE
50 READ B(I)
60 PRINT B(I)*I;
70 NEXT I
80 DATA 20
90 END
```
```
10 DIM B(10)
20 WAIT 32
30 RESTORE 100
40 FOR I=1 TO 3
50 READ B(I)
60 PRINT B(I)*I;
70 NEXT I
80 DATA 20
90 DATA 30
100 DATA 40
110 DATA 50
120 DATA 60
130 DATA 70
140 DATA 80
150 END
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

### PRINT
* 画面に表示します
* 以下のようなバリエーションがあります。

```
10 A=123:B=5/9:X$="ABCDEF":Y$="VWXYZ"
20 PRINT X$,B
30 PRINT A;B
40 PRINT X$;A;
50 PRINT Y$;B
```

* 上記プログラムを実行すると表示は以下のように変化します。
* 40の行末に";"を付けていますのでその後の表示はその後ろに追加されます

1. ABCDEF　　　　　　5.55555E-01
2. 123.5.55555556E-01
3. ABCDEF123.
4. ABCDEF123,VWXYZ5.5555555<br>
56E-01

### LPRINT
* プリンターに出力します
* 以下のようなバリエーションがあります
* LPRINTでは";"は使えないことに注意してください

```
10 A=10:B=20:X$="ABCD":Y$="XYZ"
20 LPRINT A
30 LPRINT X$
40 LPRINT A,B,X$,Y$
50 LPRINT X$:A:B
60 LPRINT
70 LPRINT A*B:
80 LPRINT Y$
```

### PAUSE
* プログラムを一時停止します（約0.8秒）

```
10 A=10:B=20:X$="ABCDEF":Y$="XYZ"
20 PAUSE A
30 PAUSE X$
40 PAUSE X$,Y$,A,B
50 PAUSE Y$;X$;
60 PAUSE A*B
```

* 上記プログラムを実行すると表示は以下のように変化します。
* 50の行末に";"を付けていますのでその後の表示はその後ろに追加されます

1. 10
2. ABCDEF
3. ABCDEF　　　　　　XUZ<br>
　　　10.　　　　　　　　　20.
4. XYZABCDEF
5. XYZABCDEF200.

### USING
* 表示フォーマットを指定します
* 基本的に数値の場合は"#"、文字の場合は"&"を使います

```
10 Z=125:X$="ABCDEF"
20 PRINT USING "##.##^";A
30 PRINT USING "&&&&&&&&";X$
40 PRINT USING "####&&&";A;X$
```

実行すると以下のような結果になります
1. 　　　　　　1.25E02
2. ABCDEF
3. 125ABC

### WAIT
* PRINTコマンドの待ち時間（表示している時間）を設定します
* WAIT のあとの数字で待ち時間を設定します
* 待ち時間は 59 で約 1秒となります
* WAIT の後に何も指定しない場合、待ち時間はリセットされます（PRINT表示で止まります）
* WAIT 0 で表示したまま次の処理を行うテクニックを良く使います

```
10 WAIT 59
20 PRINT "HELLO"
30 WAIT
```

### INKEY$
* INPUTでは処理が止まってユーザーの入力を待ちますが INKEY$ ではユーザーの入力を待たずに処理がすすみます
* 割り込み的処理になるため入力値を常に監視する必要があります
* ゲームなどリアルタイムで処理したい場合に便利です

```
10 A$=INKEY$
20 B=ASC A$
30 IF B=0 THEN GOTO 10
40 IF A$="A" THEN GOTO 60
```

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

### GOSUB / RETURN
* 行番号または指定されたラベルのサブルーチンにジャンプします。
* メインプログラムとサブルーチンの間にはENDを入れるのが望ましい。（入れないとそのままサブルーチンに入ってしまいます）
* RETURN で呼び出し元に戻ります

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
* ON の後に続く数字が1,2,3,4,...でサブルーチンをふりわけます
* ON に続く数字が指定された数より大きい場合やマイナスの場合はサブルーチンに飛ばすに次の行を実行します

```
10 INPUT A
20 ON A GOSUB 100,200,300
30 PRINT "NO"
40 END
100 PRINT "FIRST"
110 RETURN
200 PRINT "SECOND"
210 RETURN
300 PRINT "THIRD"
310 RETURN
```

### ON ... GOTO
* ON の後に続く数字が1,2,3,4,...によってジャンプ先がかわります
* ON に続く数字が指定された数より大きい場合やマイナスの場合は次の行を実行します

```
10 INPUT A
20 ON A GOTO 100,200,300
30 PRINT "NO"
40 GOTO 900
100 PRINT "FIRST"
110 GOTO 900
200 PRINT "SECOND"
210 GOTO 900
300 PRINT "THIRD"
310 GOTO 900
900 END
```

### STOP
* プログラムを停止します

## 関数

### BEEP
* Beep音を鳴らします

```
10 A=5
20 BEEP 3
30 BEEP A
```

### LET
* 後に続く計算をします
* 単体の計算の場合は省略できます
* IF文のTHENの後に計算をする場合は省略できません

```
10 I-10
20 A=5*I
30 X$=STR$(A)
40 IF I>10 THEN LET Y$=X$+".00"
```

### PASS

### REM
* 何も処理しません
* この行は無視されますので注釈等を書くことができます

```
10 REM THIS LINE HAS NO EFFECT
```
### PI
* 10桁の円周率（3.141592654）

### RANDOM / RND
* RANDOM は乱数をシャッフルします
* RNDは乱数を発生させます
* 引数が１より小さい場合、0～1までの乱数を発生させます
* 引数が整数の場合、1から指定された整数までの乱数を発生します
1. RND 0.5 --> 0～1
2. RND 2   --> 1,2
3. RND 2.5 --> 1,2,3

```
10 RANDOM
20 X=RND 10
```

### ABS
* 絶対値を取得します

```
10 A=ABS -15
20 B=ABS(-8)
20 PRINT A;B
```

### ASN
* ArcSIN
* 逆正弦を求めます

```
10 A=ASN 0.5
20 B=ASN(1)
20 PRINT A;B
```

### ACS
* ArcCOS
* 逆余弦を求めます

```
10 A=ACS 0.5
20 B=ACS(1)
20 PRINT A;B
```

### ATN
* ArcTAN
* 逆正接を求めます

```
10 A=ATN 0.5
20 B=ATN(1)
20 PRINT A;B
```

### SIN
* SIM
* 正弦を求めます

```
10 A=SIN 30
20 B=SIN(60)
20 PRINT A;B
```

### COS
* COS
* 余弦を求めます

```
10 A=COS 30
20 B=COS(60)
20 PRINT A;B
```

### TAN
* TAN
* 正接を求めます

```
10 A=TAN 30
20 B=TAN(60)
20 PRINT A;B
```

### DEG
* 度分秒から10進数度に変換します

### DMS
* 10進数度から度分秒に変換します

### EXP
* 指数

### INT
* 整数に変換します

```
10 A=INT 3.14
20 B=INT(5.56)
20 PRINT A;B
```

### LN
* 自然対数

```
10 A=LN 1
20 B=LN(2)
20 PRINT A;B
```

### LOG
* 常用対数

```
10 A=LOG 1
20 B=LOG(2)
20 PRINT A;B
```

### SGN
* 0より大きい場合は1を、0より小さい場合は-1を、0の場合は0を返します

```
10 A=SGN -30
20 B=SGN(30)
20 PRINT A;B
```

### SQR
* 平方根を求めます

```
10 A=SQR 30
20 B=SQR(30)
20 PRINT A;B
```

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


