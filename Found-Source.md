# Found Source Code
This is a list of all source code that we have discovered on various media.

## Example Code
This is one of the source code files recovered from the ZOL folder.
```
(odarec)
record odarec(55)
set   odattype:0;  tuvvwx= ttype where x=0=report calculations only, 1=go to g/l only, 2=bill, 3=bill and g/l
;4 & 5 removed 8/2/81       4=income only, 5=inc&gl, 1x=factor amounts based only on non-zero,  2x=all lses will get even distr.
;      0wx=automatic request for new % info, 1wx=only request when spec. called,
;    2,3,4,5 removed 8/02/81 2wx=auto. based on prod. mcf, 3wx=auto prod. bbl, 4wx=sales mcf, 5wx=sales bbl
;     2wx=dont calculate factors - use already enter factors
;   0vvwx=do not summarize information,  1vvwx=summarize,
;  0uvvwx=oddail lines are properties, 1uvvwx=oddail lines are partners
string odadesc(30);   description of group
define odahead1:'lease'
define odahead2:'amt  '
set odataxpc:0;  8/02/81...no longer used
set  odaacct:0;   used for summary acct number for billings
endrec
 
(odbrec)
 
record odbrec(8)
set odbgr:0
set reloda:0
endrec
 
;
(oddrec)
 
record oddrec(30)
set  oddtamt:0;  total amount this month
set  oddfactor:0; factor arrived at this month
set  odddist:0;  distribution number
set  oddamt1:0;  used to calc. % factor
set  oddamt2:0;  dr. income account number if not using acct
set  oddamt3:0;
set oddamt4:0;  head uses it for # of records in group
endrec
(oddtot)
 
record oddtotal(30)
set  oddtgramt:0;  total amount this month
set  oddtfactor:0; factor arrived at this month
set  oddtdist:0;  distribution number
set  oddtamt1:0;  used to calc. % factor
set  oddtamt2:0;  dr. income account number if not using acct
set  oddtamt3:0;
set oddtamt4:0;  head uses it for # of records in group
endrec
;
(oderec)
 
record oderec(10);   list for oddrec
set  ?lgr:0;  gr,pros,lse,sub,well#
set  relodd:0
endrec
;
(odmrec)
 
record odmrec(65)
set odmgrno:0;  group
set odmglno:0;  account
set odmvou :0;  voucher
set odmdate:0;  date
set odmvend:0;  a/p vendor
set odmamt  :0;   amount
set ?odmid:0;   property
set odmdist:0;  distr.#
string odmdesc(30);  description
endrec
;
```

## ZOL
This was found on the [CDC Finch Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Finch-Drive) that was with the Counterfeit System.

| File | Notes | Link |
| --------- | ---------- | --------- |
| ZOA | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zoa.txt) |
| ZOB2 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zob2.txt) |
| ZOC | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zoc.txt) |
| ZOD | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zod.txt) |
| ZOE | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zoe.txt) |
| ZOG | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zog.txt) |
| ZOJ | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zoj.txt) |
| ZOL | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zol.txt) |
| ZOLIB | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zolib.txt) |
| ZOO | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zoo.txt) |
| ZOT | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zot.txt) |

## YREND90
This was found on the [CDC Finch Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Finch-Drive) that was with the Counterfeit System.

| File | Notes | Link |
| --------- | ---------- | --------- |
| ZOA270 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zoa270.txt) |
| ZOJ231 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zoj231.txt) |
| ZOL261 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zol261.txt) |
| ZRP582 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zrp582.txt) |
| ZRP5@1 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zrp5@1.txt) |
| ZRV5@1 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zrv5@1.txt) |
| ZRV980 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zrv980.txt) |
| ZRV982 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/YREND90/zrv982.txt) |
| ZRVS | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/ZOL/zrvs.txt) |

## Data6
This was a lone source code file in the root directory of one of the removable platters.

| File | Notes | Link |
| --------- | ---------- | --------- |
| ZOR100 | Currently unsure of what this source code is for | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/DATA6/zor100.txt) |

## General Ledger
This is the full source code, JCL and CPL, for the General Ledger Application.

| File | Type/Notes | Link |
| --------- | ---------- | --------- |
| BLDGL | JCL file to build GL on a new platter | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/BLDGL.txt) |
| FILD | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/FILD.txt) |
| FINS | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/FINS.txt) |
| GLACC1 | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLACC1.txt) |
| GLAUDT | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLAUDT.txt) |
| GLBCOM | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLBCOM.txt) |
| GLBRN | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLBRN.txt) |
| GLBUDG | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLBUDG.txt) |
| GLCLEA | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLCLEA.txt) |
| GLCOVE | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLCOVE.txt) |
| GLDDAT | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLDDAT.txt) |
| GLEAN | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLEAN.txt) |
| GLEDGE | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLEDGE.txt) |
| GLF56 | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLF56.txt) |
| GLFCOM | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLFCOM.txt) |
| GLFINC | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLFINC.txt) |
| GLFINS | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLFINS.txt) |
| GLHD | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLHD.txt) |
| GLHREP | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLHREP.txt) |
| GLINIT | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLINIT.txt) |
| GLMAST | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLMAST.txt) |
| GLMDAT | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLMDAT.txt) |
| GLMENU | JCL file that is the primary start file for the application | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLMENU.txt) |
| GLNDAT | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLNDAT.txt) |
| GLNEW | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLNEW.txt) |
| GLOOK | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLOOK.txt) |
| GLPACK | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLPACK.txt) |
| GLPRIO | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLPRIO.txt) |
| GLREPO | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLREPO.txt) |
| GLSRNK | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLSRNK.txt) |
| GLSUB | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLSUB.txt) |
| GLSUBG | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLSUBG.txt) |
| GLTRAN | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLTRAN.txt) |
| GLTRIA | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLTRIA.txt) |
| GLTTRA | JCL file | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/GLTTRA.txt) |

| File | Type/Notes | Link |
| --------- | ---------- | --------- |
| G | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/G.txt) |
| ZGL500 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL500.txt) |
| ZGL501 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL501.txt) |
| ZGL502 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL502.txt) |
| ZGL503 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL503.txt) |
| ZGL504 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL504.txt) |
| ZGL505 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL505.txt) |
| ZGL506 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL506.txt) |
| ZGL507 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL507.txt) |
| ZGL508 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL508.txt) |
| ZGL509 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL509.txt) |
| ZGL510 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL510.txt) |
| ZGL511 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL511.txt) |
| ZGL512 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL512.txt) |
| ZGL514 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL514.txt) |
| ZGL530 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL530.txt) |
| ZGL531 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL531.txt) |
| ZGL532 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL532.txt) |
| ZGL534 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL534.txt) |
| ZGL535 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL535.txt) |
| ZGL536 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL536.txt) |
| ZGL537 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL537.txt) |
| ZGL538 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL538.txt) |
| ZGL540 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL540.txt) |
| ZGL541 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL541.txt) |
| ZGL543 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL543.txt) |
| ZGL544 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL544.txt) |
| ZGL545 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL545.txt) |
| ZGL546 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL546.txt) |
| ZGL547 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL547.txt) |
| ZGL548 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL548.txt) |
| ZGL549 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL549.txt) |
| ZGL550 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL550.txt) |
| ZGL551 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL551.txt) |
| ZGL552 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL552.txt) |
| ZGL553 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL553.txt) |
| ZGL554 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL554.txt) |
| ZGL560 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL560.txt) |
| ZGL565 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL565.txt) |
| ZGL570 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL570.txt) |
| ZGL575 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL575.txt) |
| ZGL580 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL580.txt) |
| ZGL581 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL581.txt) |
| ZGL585 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL585.txt) |
| ZGL588 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL588.txt) |
| ZGL589 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL589.txt) |
| ZGL590 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL590.txt) |
| ZGL591 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL591.txt) |
| ZGL595 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL595.txt) |
| ZGL596 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZGL596.txt) |
| ZRPD00 | CPL source code | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Found%20Source/GLLIBR/ZRPD00.txt) |