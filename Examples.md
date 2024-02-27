Following are some **example** [[cookbooks|cookbook]].

<pre>
//PARSER: 1
//AUTHOR: alphappy
/NAME: CRAWLTURNFLY
U~5
DR~20
L~7
R~4
>label 1
  L~3
  R~3
>goto 1 unless scug touch ceiling

/NAME: REFERENCE EIJUMP
U
>label 1
  L
>goto 1 unless scug want Rock
LG
>label 2
  L
>goto 2 unless scug touch wall
R~15
RDJ~2
R~12
LT
RJ~5
>label 3
  RJ
>goto 3 unless scug touch floor
</pre>

<pre>
//PARSER: 1
//AUTHOR: alphappy
/NAME: TIME TO GET FUNKY
~95
>execute chacha/TO THE RIGHT NOW
~60
>execute chacha/TO THE LEFT
LU
~60
>execute chacha/TAKE IT BACK NOW YALL
U
~45
>execute chacha/ONE HOP THIS TIME
RU
~37
>execute chacha/ONE HOP THIS TIME
U
~51
>execute chacha/RIGHT FOOT TWO STOMPS
~46
>execute chacha/LEFT FOOT TWO STOMPS
~31
>execute chacha/SLIDE TO THE LEFT
~50
>execute chacha/SLIDE TO THE RIGHT
~48
>execute chacha/CRISS CROSS
~45
>execute chacha/CRISS CROSS
~16
>execute chacha/CHA CHA REAL SMOOTH

/NAME: TO THE RIGHT NOW
R~13
LJ~2
R~5

/NAME: TO THE LEFT
L~13
RJ~2
L~5

/NAME: ONE HOP THIS TIME
G~5
FDJ~2
F~10
BT
FJ
>label 1
  FDJ
>goto 1 unless scug touch floor

/NAME: RIGHT FOOT TWO STOMPS
RJ~2
~15
RJ~2
~15

/NAME: LEFT FOOT TWO STOMPS
LJ~2
~15
LJ~2
~15

/NAME: SLIDE TO THE LEFT
U~5
LDJ~2
LJ~15
U~5

/NAME: SLIDE TO THE RIGHT
U~5
RDJ~2
RJ~15
U~5

/NAME: CRISS CROSS
F
D
DJ
~15
B
BU~2
B
~1
J
DJ~1
J~20
U

/NAME: CHA CHA REAL SMOOTH
DR
DR~10
L~7
R~4
>label 1
  L~3
  R~3
>goto 1 unless scug touch ceiling

/NAME: TAKE IT BACK NOW YALL
DR
~5
L~1
~1
L~1
~1
L~1
~1
L~1
~1
L~1
~1
L~1
~1
L~1
~1
L~1
~1
L~1
~1
</pre>