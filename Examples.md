Following is an example of a [[cookbook]].

<pre>
//PARSER: 1
//AUTHOR: alphappy
/NAME: CRAWLTURNFLY
U~5
DR
~10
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