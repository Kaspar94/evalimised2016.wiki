# Optimeerimine

Testisime kasutades veebilehte http://tools.pingdom.com ja https://developers.google.com/speed/pagespeed/insights/

Enne optimeerimist Pingdom hinnang:

* Perf. grade 79/100
* Requests 11
* Load time 293ms
* Page size 216.5kB

-----
Esimene optimeerimine:
Leverage Browser Caching - laetavate failide hoidmine veebibrauseri vahemälus, et ei peaks alati neid serverist küsima.
Muutsime .htaccess faili selle juhendi järgi: https://varvy.com/pagespeed/leverage-browser-caching.html

Pingdom hinnang pärast esimest optimeerimist:

* Perf. grade 88/100
* Load time 1.61s
* Page size 217.0kB

-----
Google soovitab CSS koodi HTML faili panna. See pole mõistlik, sest kasutame Bootstrappi ja koodi on palju.
Lubasime failide kompressiooni .htaccess failis.
Aitas järgnev: http://stackoverflow.com/questions/3641197/how-to-specify-vary-accept-encoding-header-in-htaccess

Pingdomi hinnang pärast teist optimeerimist:

* Perf. grade 97/100
* Load time 216ms
* Page size 96.6kB

-----

Kokkuvõtteks vähenes lehekülje suurus enam kui kaks korda ja lehekülje jõudlushinnang suurenes 20 võrra, olles maksimumile väga lähedal.