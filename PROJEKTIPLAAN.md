### PROJEKTI EESMÄRK

Projektiks on e-valimiste keskkond, mille kaudu on võimalik seada üles kanditatuure, hääletada, vaadata kandidaate ja erakondi, jälgida statistikat reaalajas.


### Tehnoloogiad ja kodeerimiskeeled
* HTML
* CSS
* PHP
* MySQL
* CodeIgniter
* Bootstrap
* Ajax
* JQuery
* HybridAuth
* JavaScript


### PROJEKTIMEESKOND

* Kaspar Kliimask
* Märt Sessman
* Marvin Maran

Kaspar tegeleb rohkem back-end arendusega, sh andmebaas. Marvin tegeleb CSSi ja HTMLi kirjutamisega ehk siis front-end ning samuti HTML ja CSS kehtivuse kontrollimisega ning standarditele vastamisega. Märt tegeleb kõigega, kuid tema põhipädevus on JavaScript.
Otsest projektijuhti meil valitud ei ole. Proovime eksperimenteerida ilma juhita, koos otsuseid vastu võttes ja üksteiselt nõu küsides.
Ülesanded jagunevad vastavalt sellele, millele igaüks rohkem rõhku plaanib panna ehk eelnevalt kirjeldatud kohustused iga tiimiliikme kohta. 
Tööd teeme kodudes ning suheldes suhtlusvõrgustike kaudu.


### PROJEKTI ÜLESANDED

Jooksvalt ehk alates teisest etapist iga esitatud vahetulemuse puhul kontrollitavad (kokku 72 punkti):
* (X)HTML kehtivus (2p/etapp)
* CSS kehtivus (2p/etapp)
* Kujundus, sisu ja loogika on eraldatud (CSS, HTML, Javascript, server-side code, andmebaas) (2p/etapp)
* Vastavus WCAG 2.0 standardile (validaator) (NB! Kõiki nõudeid ei saa automaat kontrollida):
Tase AA (1p/etapp)
Tase AAA (2p/etapp)
* Veebilehitsejate tugi (1p/etapp)
* Aknasuuruste tugi (1p/etapp)
* Heade praktikate järgimine (3p/etapp)
Veebilehitseja edasi-tagasi nuppude tugi (ka Javascriptiga uuendatud lehtede korral)
Infoturbe heade praktikate järgimine
Paroole ei tohi olla koodihoidlas
SQL päringud on parametriseeritud
XSS tõrje
SQL päringute head praktikad
Rakendus ei teosta INSERT ega UPDATE päringuid (protseduuride kasutamine andmete muutmiseks)
Rakendus ei teosta SELECT päringuid mittekonstantsetel tabelitel (vaadete kasutamine andmete pärimiseks)
POST, GET, PUT, HEAD jt. käskude korrektne kasutamine
URI-de korrektne kasutamine
Põhifunktsionaalsus (st. kõik, mis ei ole mugavusfunktsionaalsus) töötab ka Javascriptita (käitumine võib erineda javascripti toe korral käitumisest)
Reaktiivsete/kohanduvate veebipraktikate järgimine
suhtühikute kasutamine absoluutsete asemel (st. mõõtude puhul absoluutühikuid kasutatakse vaid piltide ja muu rastergraafika juures, mujal on kasutuses suhtühikud)
Aknalaiusega arvestav CSS (veebilehe sisu ümber paigutamine veebilehitseja akna laiust arvestdes)
Koodi dokumenteerimine



Igal etapil esitame valitud alamhulga alltoodud ülesannete lahendustest või kasutatud võtetest:

Tehnilised võtted (norm 76 punkti):
Lihtsad võtted (1p/võte):
* Andmete salvestamine andmebaasi
* Andmebaasi andmete esitamine (sh. JOIN lause)
* Agregeeritud andmete esitamine
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (Soovitatud raamat: JavaScript: The Good Parts - võimalik laenutada ka kooli raamatukogust)
* Leheosade hilisem laadimine
* Interaktiivne ehk rakendusesisene abiinfo
* AJAX viited (bookmarks)
* Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
* CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili
* Rakenduse koodirepositooriumi üles seadmine (tähtajaline, 1. etapp)
Keskmise keerukusega võtted (3p/võte):
* Andmete surumine (st. data push)
* Pangalingi kasutamine
* Autentimine (Facebook, Google Account, Live Id, OpenId, LDAP/Kerberos, ...)
* AJAX kasutamine
* Veebilehel sisu esitamine kaardil
* Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
* XML-põhiste keelte kooskasutus (HTML laiendamine teiste keeltega kasutades nimeruume elementide, töötlusjuhiste ja atribuutide eristamiseks)
* Mitmekeelne kasutajaliides
* Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
* Prototüüp (tähtajaline, 1. etapp)
Keerukamad võtted (6p/võte)
* Autentimine (ID-kaart)
* Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?) (tähtajaline, 6. etapp)
* Automaattestid (tähtajaline, 6. etapp)
* Jõudlustestid (tähtajaline, 6. etapp)
* Rakenduse ülesseadmine testkeskkonda (tähtajaline, 2. etapp)
* Projektiplaan (tähtajaline, 2. etapp)
* Funktsionaalsus (kokku 5p)
Funktsionaalsusest realiseeritud järgmine 20% (punktid ei kahane ajas)
Võtete tähtaeg on 4. etapp (va. kus on märgitud teisiti). Võtte eest saadavad punktid arvutatakse valemiga

võtte punktid * (1 + 0,2 * (tähtaja etapp - esitamise etapp)).
Seega hilinemine kaotab 20% punktidest/etapp ja varem esitamine annab juurde 20% punktidest/etapp.

Näiteks AJAX implementeerimine 4. etapiks annab 3*(1+0,2*(4-4))=3p, 6. etapiks annab ainult 3*(1+0,2*(4-6))=1,8p ja 2. etapiks 3*(1+0,2*(4-2))=4,2p.


### PROJEKTI TEGEVUSKAVA

Etapp	Tähtaeg	
Etapp 1 (1n)	14.02	 
Etapp 2 (3n)	06.03	
Etapp 3 (3n)	27.03	
Etapp 4 (2n)	10.04	 
Etapp 5 (2n)	24.04	 
Etapp 6 (2n)	08.05	 
Etapp 7 (2n)	22.05

Esitada esialgne tööülesannete jaotus kasutades Github tööülesannete halduslahenduse võimalusi. 
NB! Veenduge, et teie plaanitud ajakavasse jääks piisavalt varuaega ootamatustega tegelemiseks.
Veenduge ja näidake praktikumikaaslastele, et planeeritud ajakava alusel te teenite projekti eest vähemalt 50 punkti.

Projekti plaaniga hindate, mis funktsionaalsus võiks olla mis etapiks tehtud. Oodatav on, et teie ennustused on väga suure veaga - teil puudub ju eelnev kogemus vastavate hinnangute andmisel. Projekti lõpus saate te oma hinnangutele tagasi vaadata ning omad järeldused teha. Planeerimisel on abiks majandusteadustes planeerimisel kasutatava Pareto reegli või selle lihtsustuste järgimine. Tiheda tähtaegade kuid paindliku funktsionaalsusega projektides on otstarbekas järgida väledaid projektihaldusmetoodikaid nagu Scrum