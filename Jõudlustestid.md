# Jõudlustestid

Algselt üritasime jõudlust testida loadimpact.com lehel, aga see andis address errori meie veebilehele.
Seejärel kasutasime lehekülge blazemeter.com, et hinnata 20 samaaegse kasutaja korral koormust veebirakendusele.
Abiks oli veel loader.io.
Testisime jõudlust leheküljel Tulemused, mis kasutab kõige rohkem javascript koodi.

Blazemeter.com testi tulemus:
https://a.blazemeter.com/app/?public-token=gPr6EhCoAOUJ0KRp8ylBUHdzxvT6O5j2OhbAHWHyZPmsh2kIdp#masters/15382182/summary
![Blazemeter](http://puu.sh/oKKCt/53de95986a.png)
Sellelt on hästi näha, et 20 inimese puhul samaaegselt on veebileht stabiilne ja laadimisajad rahuldavad. Samas on märgata graafikus kaht suurt parabooli. Sel ajal jooksutasime paralleelselt loader.io testi, mis võimaldab oluliselt suuremat koormust leheküljele anda, viies selle lõpuks kinnijooksmiseni (10000 kasutajat 1 minuti jooksul).

Loader.io viisime läbi mitu testi, neist viimane:
http://bit.ly/275rPcJ
![Loader.io 1](http://puu.sh/oKLla/d3b450c873.png)
Näitab, et lehekülg veel funktsioneerib, kui minuti jooksul peaks 4000 inimest saiti külastama.

http://bit.ly/23zKb0N
![Loader.io 2](http://puu.sh/oKLtr/3256c7fe8d.png)
Siit on näha, et kui samaaegsete kasutajate arv kasvab juba üle 100, siis muutub veebileht märgatavalt aeglasemaks ja mitmed kasutajad saavad ka timeoute.

Kuna optimeerimine oli juba enne testide tegemist tehtud (vaata Optimeerimine - https://github.com/Kaspar94/evalimised2016/wiki/Optimeerimine), siis jõudlust parandada rohkem ei saa.



