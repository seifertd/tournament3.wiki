# Parallel Possibilities Report

Using the `test/fifty_entries` sample pool with `results.txt` commented so that 34 teams remain, running
on a 12 core 81SX Legion Y540-15IRH with 32G of RAM:

```
➜ ./parallel.sh test/fifty_entries 
Submitted 16 background jobs ...
tail -f /tmp/p0.txt
<user>    328170  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 0 -n 16 -f bin -p poss
<user>    328171  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 1 -n 16 -f bin -p poss
<user>    328172  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 2 -n 16 -f bin -p poss
<user>    328173  0.0  0.0   3404  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 3 -n 16 -f bin -p poss
<user>    328174  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 4 -n 16 -f bin -p poss
<user>    328175  0.0  0.0   3404  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 5 -n 16 -f bin -p poss
<user>    328176  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 6 -n 16 -f bin -p poss
<user>    328177  0.0  0.0   3412  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 7 -n 16 -f bin -p poss
<user>    328178  0.0  0.0   3412  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 8 -n 16 -f bin -p poss
<user>    328179  0.0  0.0   3404  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 9 -n 16 -f bin -p poss
<user>    328180  0.0  0.0   3412  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 10 -n 16 -f bin -p poss
<user>    328181  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 11 -n 16 -f bin -p poss
<user>    328182  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 12 -n 16 -f bin -p poss
<user>    328183  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 13 -n 16 -f bin -p poss
<user>    328184  0.0  0.0   3404  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 14 -n 16 -f bin -p poss
<user>    328185  0.0  0.0   3408  2432 pts/0    R+   19:15   0:00 ./pool -d test/fifty_entries -b 15 -n 16 -f bin -p poss
<user>    328187  0.0  0.0   9084  2560 pts/0    S+   19:15   0:00 grep pool

➜ tail -f /tmp/p0.txt 
DFS BPS:       279765 100% ELAPSED: 00:31:59

➜ ./pool -d test/fifty_entries scores 
Supercalifragilistic Pool: Leaderboard
                           Curr  Max  Correct Champ/  Tie            Round Scores
Rank          Name        Score Score  Picks   Live? Break Diff  1   2   3   4   5   6
---- -------------------- ----- ----- ------- ------ ----- ---- --- --- --- --- --- ---
   1               entry4    97   200  63.33%  moo Y   146   ?   97   0   0   0   0   0
   2              entry23    94   271  66.67%  Cat Y   145   ?   94   0   0   0   0   0
   2              entry32    94   223  66.67%  lan Y   134   ?   94   0   0   0   0   0
   4              entry50    92   257  60.00%  Cha Y   130   ?   92   0   0   0   0   0
   4               entry9    92   235  60.00%  Cha Y   119   ?   92   0   0   0   0   0
   6              entry26    88   263  56.67%  mor Y   103   ?   88   0   0   0   0   0
   7              entry30    84   259  70.00%  slu Y   133   ?   84   0   0   0   0   0
   8              entry21    82   271  53.33%  amp Y   148   ?   82   0   0   0   0   0
   9              entry17    79   206  43.33%  sec Y   136   ?   79   0   0   0   0   0
   9              entry38    79   181  56.67%  rap Y   119   ?   79   0   0   0   0   0
  11              entry14    75   205  56.67%  dum Y   129   ?   75   0   0   0   0   0
  12              entry33    73   262  63.33%  fan Y   110   ?   73   0   0   0   0   0
  12              entry16    73   196  56.67%  moo Y   100   ?   73   0   0   0   0   0
  14               entry7    72   233  63.33%  lan Y   136   ?   72   0   0   0   0   0
  15              entry47    68   188  60.00%  wil Y   131   ?   68   0   0   0   0   0
  16              entry19    66   170  60.00%  par N   131   ?   66   0   0   0   0   0
  16              entry41    66   161  53.33%  gri Y   105   ?   66   0   0   0   0   0
  18              entry28    65   203  50.00%  mus Y   145   ?   65   0   0   0   0   0
  18              entry10    65   191  60.00%  sho Y   139   ?   65   0   0   0   0   0
  20              entry37    64   155  40.00%  max N   136   ?   64   0   0   0   0   0
  21               entry3    63   236  60.00%  dum Y   111   ?   63   0   0   0   0   0
  22               entry1    62   163  50.00%  lan Y   122   ?   62   0   0   0   0   0
  23              entry20    61   162  50.00%  dee Y   106   ?   61   0   0   0   0   0
  23              entry24    61   110  43.33%  Big N   145   ?   61   0   0   0   0   0
  25              entry34    57   131  46.67%  coe N   123   ?   57   0   0   0   0   0
  26              entry15    56   126  43.33%  bar N   146   ?   56   0   0   0   0   0
  27              entry46    54   140  43.33%  mus Y   109   ?   54   0   0   0   0   0
  28               entry6    52   203  43.33%  ten Y   109   ?   52   0   0   0   0   0
  29              entry13    50   157  53.33%  Wis Y   137   ?   50   0   0   0   0   0
  30              entry48    48   108  33.33%  ram N   137   ?   48   0   0   0   0   0
  30              entry25    48   101  43.33%  bla N   143   ?   48   0   0   0   0   0
  32               entry2    47   126  36.67%  sid N   135   ?   47   0   0   0   0   0
  33              entry27    45   109  46.67%  gre N   125   ?   45   0   0   0   0   0
  33              entry11    45   100  40.00%  pkd N   112   ?   45   0   0   0   0   0
  35              entry42    44   148  50.00%  moo Y   117   ?   44   0   0   0   0   0
  35              entry18    44   124  43.33%  Cle N   104   ?   44   0   0   0   0   0
  35              entry44    44    77  36.67%  blo N   104   ?   44   0   0   0   0   0
  38              entry36    43   208  50.00%  aba Y   138   ?   43   0   0   0   0   0
  39              entry45    41   120  50.00%  end N   129   ?   41   0   0   0   0   0
  40              entry43    40   127  46.67%  pkd N   125   ?   40   0   0   0   0   0
  41              entry29    39   149  36.67%  mas Y   116   ?   39   0   0   0   0   0
  42              entry22    38    72  36.67%  wor N   105   ?   38   0   0   0   0   0
  43               entry8    37   158  43.33%  rap Y   102   ?   37   0   0   0   0   0
  43              entry49    37    94  33.33%  gre N   121   ?   37   0   0   0   0   0
  43              entry39    37    65  36.67%  sca N   110   ?   37   0   0   0   0   0
  46              entry12    36   144  40.00%  rap Y   117   ?   36   0   0   0   0   0
  47              entry35    33   112  33.33%  cla Y   122   ?   33   0   0   0   0   0
  48              entry31    27   170  46.67%  moo Y   144   ?   27   0   0   0   0   0
  48               entry5    27   112  36.67%  ext Y   111   ?   27   0   0   0   0   0
  50              entry40    25   126  33.33%  foe Y   113   ?   25   0   0   0   0   0
There are 34 teams and 33 games remaining,  8.590B possible outcomes

➜ ./pool -d test/fifty_entries -r poss
There are 34 teams and 33 games remaining,  8.590B possible outcomes
Supercalifragilistic Pool: Possibilities Report
                      Min  Max  Curr  Max    Win   Times  Times
              Name   Rank Rank Score Score Chance   Won    Tied Top Champs          
             entry23    1   25    94   271  23.77 2.042B   104M Cat,foe,wil,ane,hea
             entry26    1   23    88   263  13.75 1.181B 75.48M mor,cir,gri,mas,ove
             entry32    1   28    94   223  11.00 944.9M 71.83M lan,pos,dur,wid,pin
             entry30    1   28    84   259   9.10 781.4M 54.22M slu,dis,mus,hea,dee
              entry9    1   24    92   235   8.02 688.5M 69.95M Cha,ane,mus,mas,spl
             entry50    1   29    92   257   7.42 637.4M 60.67M sho,Cha,aba,pos,cir
              entry4    1   24    97   200   5.94   510M 40.89M moo,spl,wid,ext,mas
             entry33    1   37    73   262   5.81 498.9M 34.45M fan,cla,ove,can,ane
             entry21    1   32    82   271   4.18 359.3M 27.49M amp,mus,spl,hea,aba
              entry3    1   42    63   236   2.07 178.2M 15.44M dum,can,ten,mas,pos
              entry7    1   40    72   233   1.18 101.2M 10.55M lan,aba,dis,spl,ext
             entry14    1   38    75   205   1.14 97.79M 9.254M dum,dee,mas,dis,gri
             entry47    1   43    68   188   0.80 68.97M 6.916M wil,mas,gri,wid,pin
             entry38    1   36    79   181   0.78 67.08M 6.681M rap,wil,spl,wid,ext
             entry17    1   35    79   206   0.41 35.62M 4.125M sec,mus,gri,sho,mas
             entry41    1   40    66   161   0.31 26.67M 4.206M gri,wid,aba,spl,pos
             entry10    1   40    65   191   0.27 23.03M 3.827M sho,cla,cir,ext,aba
             entry28    1   43    65   203   0.14 12.14M 1.594M mus,cir,lan,gri,pin
             entry20    1   45    61   162   0.10 8.645M 1.455M dee,pin,ten,cla,mas
             entry36    1   50    43   208   0.10 8.477M 1.084M aba,dur,dis,ten,cla
             entry16    1   38    73   196   0.09 7.753M 1.238M moo,foe,sec,ext,aba
             entry19    1   42    66   170   0.06 4.815M 1.186M cla,spl,aba,ext,wid
              entry6    1   47    52   203   0.05 4.058M 850.6K ten,ext,aba,cir,wid
             entry13    1   48    50   157   0.03 2.754M 374.7K Wis,cir,ext,pin,gri
             entry29    1   50    39   149   0.01 688.4K 175.1K mas
              entry1    1   43    62   163   0.01 513.1K 134.5K lan,spl,pos,can,wil
              entry8    1   50    37   158   0.00 345.9K 56.90K rap,pos,pin,can,Wis
             entry12    1   50    36   144   0.00 75.65K 23.44K rap,ane,ext,dee,aba
             entry31    1   50    27   170   0.00 74.30K 17.18K moo,ane,dee,ext,aba
             entry34    1   48    57   131   0.00 40.39K 31.35K wid,mas,pin,ove,gri
             entry37    1   43    64   155   0.00 11.11K   4440 ten,aba,foe,gri,pin
             entry46    1   49    54   140   0.00   9364   9234 mus
             entry42    2   49    44   148   0.00      0      0 
             entry35    2   50    33   112   0.00      0      0 
             entry43    3   50    40   127   0.00      0      0 
             entry15    3   47    56   126   0.00      0      0 
             entry40    3   50    25   126   0.00      0      0 
              entry2    3   50    47   126   0.00      0      0 
             entry45    3   50    41   120   0.00      0      0 
              entry5    3   50    27   112   0.00      0      0 
             entry18    4   50    44   124   0.00      0      0 
             entry24    5   45    61   110   0.00      0      0 
             entry27    5   50    45   109   0.00      0      0 
             entry25    7   50    48   101   0.00      0      0 
             entry48    8   50    48   108   0.00      0      0 
             entry11    9   50    45   100   0.00      0      0 
             entry49   12   50    37    94   0.00      0      0 
             entry44   20   50    44    77   0.00      0      0 
             entry22   22   50    38    72   0.00      0      0 
             entry39   27   50    37    65   0.00      0      0 
```

On an M1 mac, we can get even better:

```
There are 36 teams and 35 games remaining, 34.36B possible outcomes
2024 NCAA BB Tourny: Americorp Challenge: Possibilities Report
                      Min  Max  Curr  Max    Win   Times  Times
              Name   Rank Rank Score Score Chance   Won    Tied Top Champs   
                SD     1   13   130   430   25.28 8.688B   274M Duk,Gon,Ala,Ore,Ill
             Rando     1   13   135   437   21.64 7.437B 240.4M Tex,Ari,WSt,MSU,Yal
                TS     1   13   110   444   20.08 6.901B   194M Bay,Nwn,LWd,TCU,Duq 
                CT     1   13   110   444   15.37 5.280B   185M Kan,IoS,MSU,NCS,Wis
              DAS2     1   13   118   400    8.43 2.896B 137.7M Hou,IoS,Cre,UNC,SDS
                CC     1   13   116   379    3.55 1.219B 73.00M UCn,Mar,Ill,UNC,NCS
                SC     1   13   117   350    2.32 797.9M 49.32M Pur,IoS,UNC,Wis,Yal
             Glory     1   13    98   323    0.66   226M 19.63M UCn,Ten,NCS,A&M,Yal
             Smirk     1   13    96   292    0.59 201.8M 16.47M Cle,TCU,A&M,Ten,Cdo
              DAS1     1   13    91   305    0.23 80.27M 8.398M Pur,Ari,Yal,Duq,SDS
                AM     1   13    93   300    0.07 24.97M 2.180M Hou,Yal,Duq,MSU,Ari
                SB     1   13    92   298    0.02 6.946M 765.9K UCn,Ill,GCy,Day,Cle
               Dot     1   13    95   266    0.02 6.764M 958.6K UNC,Yal,Duq,SDS,Ill
```