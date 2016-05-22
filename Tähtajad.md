_Alljärgnevalt on kirjeldatud, mis võtted jõudsime, mis tähtajaks valmis_

_Etapp	/ Tähtaeg_

**Etapp 1 (1n)	14.02**

1. Rakenduse koodirepositooriumi üles seadmine 
2. Prototüüp

***

 
**Etapp 2 (3n)	06.03**

1. Rakenduse ülesseadmine testkeskkonda
2. Projektiplaan
3. Andmebaasi andmete esitamine
4. Autentimine (Facebook, Google Account, Live Id, OpenId, LDAP/Kerberos, ...)
5. Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)


***


**Etapp 3 (3n)	27.03**

1. Andmete salvestamine andmebaasi
2. Agregeeritud andmete esitamine (application/models/Model_kand.php : getVotes())
3. Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
4. Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
5. CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili
6. AJAX kasutamine (ajax päringud jQueryiga - assets/js/ajaxRequest.js)


***


**Etapp 4 (2n)	10.04** 

1. Data push (long polling) - assets/js/ajaxRequest.js

***


**Etapp 5 (2n)	24.04**

1. Leheosade hilisem laadimine - assets/js/ajaxRequest.js (showKandidaat(), sait/haaleta)

***


**Etapp 6 (2n)	08.05**

1. Optimeerimine
2. Jõudlustestid
3. Funktsionaalsus

***

**Etapp 7 (2n)	22.05**

1. Mitmekeelne kasutajaliides
2. Automaattestid (http://valimised16.cs.ut.ee/automaattestid/testidSuite.html)