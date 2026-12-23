# Romania — OpenStreetMap places and cities

The named places and the cities of **Romania** (RO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 364,629 places in 29 part(s) of this repository
- 20,175 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 28,647 transport stops and 1,632 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **133 cities**, **320 towns** and 19,722 smaller settlements, 20,175 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Adjud | city | 46.0999 | 27.1802 |
| Adjud | city | 46.1009 | 27.1799 |
| Aiud | city | 46.3109 | 23.7187 |
| Alba Iulia | city | 46.0683 | 23.5665 |
| Alexandria | city | 43.9691 | 25.3308 |
| Alexandria | city | 43.9702 | 25.3288 |
| Arad | city | 46.1754 | 21.3196 |
| Bacău | city | 46.5560 | 26.9154 |
| Baia Mare | city | 47.6566 | 23.5720 |
| Beiuș | city | 46.6668 | 22.3527 |
| Bistrița | city | 47.1327 | 24.4964 |
| Blaj | city | 46.1742 | 23.9225 |
| Botoșani | city | 47.7451 | 26.6600 |
| Brad | city | 46.1302 | 22.7921 |
| Brașov | city | 45.6525 | 25.6106 |
| Brăila | city | 45.2716 | 27.9743 |
| București | city | 44.4361 | 26.1027 |
| Buzău | city | 45.1485 | 26.8168 |
| Buzău | city | 45.1490 | 26.8307 |
| Bârlad | city | 46.2275 | 27.6690 |
| Băilești | city | 44.0231 | 23.3450 |
| Calafat | city | 43.9943 | 22.9337 |
| Caracal | city | 44.1116 | 24.3471 |
| Caracal | city | 44.1123 | 24.3463 |
| Caransebeș | city | 45.4106 | 22.2182 |
| Carei | city | 47.6829 | 22.4695 |
| Cluj-Napoca | city | 46.7694 | 23.5900 |
| Codlea | city | 45.6924 | 25.4490 |
| Constanța | city | 44.1767 | 28.6508 |
| Craiova | city | 44.3190 | 23.7966 |
| Curtea de Argeș | city | 45.1438 | 24.6692 |
| Curtea de Argeș | city | 45.1469 | 24.6780 |
| Câmpia Turzii | city | 46.5472 | 23.8870 |
| Câmpina | city | 45.1257 | 25.7348 |
| Câmpina | city | 45.1341 | 25.7426 |
| Câmpulung | city | 45.2252 | 25.0133 |
| Câmpulung | city | 45.2698 | 25.0439 |
| Câmpulung Moldovenesc | city | 47.5298 | 25.5598 |
| Călărași | city | 44.1962 | 27.3313 |
| Călărași | city | 44.2026 | 27.3338 |
| Dej | city | 47.1427 | 23.8760 |
| Deva | city | 45.8817 | 22.9009 |
| Domnești | city | 45.2068 | 24.8383 |
| Dorohoi | city | 47.9538 | 26.3970 |
| Dorohoi | city | 47.9554 | 26.4008 |
| Drobeta-Turnu Severin | city | 44.6258 | 22.6532 |
| Drăgășani | city | 44.6592 | 24.2643 |
| Focșani | city | 45.6973 | 27.1857 |
| Făgăraș | city | 45.8449 | 24.9703 |
| Fălticeni | city | 47.4609 | 26.3008 |
| Galați | city | 45.4338 | 28.0549 |
| Gheorgheni | city | 46.7214 | 25.5999 |
| Gherla | city | 47.0288 | 23.9077 |
| Giurgiu | city | 43.8961 | 25.9656 |
| Giurgiu | city | 43.9005 | 25.9563 |
| Hunedoara | city | 45.7574 | 22.9074 |
| Huși | city | 46.6720 | 28.0621 |
| Huși | city | 46.6762 | 28.0640 |
| Iași | city | 47.1616 | 27.5838 |
| Lugoj | city | 45.6863 | 21.9063 |
| Lupeni | city | 45.3540 | 23.2083 |
| Mangalia | city | 43.8148 | 28.5648 |
| Mangalia | city | 43.8151 | 28.5830 |
| Marghita | city | 47.3466 | 22.3415 |
| Medgidia | city | 44.2415 | 28.2798 |
| Medgidia | city | 44.2443 | 28.2696 |
| Medgidia | city | 44.2602 | 28.2693 |
| Mediaș | city | 46.1625 | 24.3474 |
| Miercurea Ciuc | city | 46.3614 | 25.8027 |
| Moinești | city | 46.4694 | 26.4795 |
| Moinești | city | 46.4745 | 26.4902 |
| Moreni | city | 44.9831 | 25.6454 |
| Moreni | city | 44.9860 | 25.6407 |
| Motru | city | 44.8011 | 22.9679 |
| Motru | city | 44.8044 | 22.9685 |
| Odorheiu Secuiesc | city | 46.3047 | 25.2950 |
| Oltenița | city | 44.0905 | 26.6407 |
| Onești | city | 46.2520 | 26.7702 |
| Oradea | city | 47.0549 | 21.9285 |
| Orăștie | city | 45.8368 | 23.1959 |
| Orșova | city | 44.7267 | 22.3974 |
| Pașcani | city | 47.2481 | 26.7256 |
| Pașcani | city | 47.2511 | 26.7274 |
| Petroșani | city | 45.4141 | 23.3740 |
| Piatra-Neamț | city | 46.9288 | 26.3780 |
| Piatra-Neamț | city | 46.9320 | 26.3695 |
| Pitești | city | 44.8573 | 24.8721 |
| Ploiești | city | 44.9417 | 26.0236 |
| Reghin | city | 46.7797 | 24.7000 |
| Reșița | city | 45.2890 | 21.8879 |
| Roman | city | 46.9253 | 26.9284 |
| Roman | city | 46.9327 | 26.9323 |
| Roșiorii de Vede | city | 44.1084 | 24.9952 |
| Râmnicu Sărat | city | 45.3841 | 27.0508 |
| Râmnicu Sărat | city | 45.3854 | 27.0417 |
| Râmnicu Vâlcea | city | 45.1032 | 24.3647 |
| Rădăuți | city | 47.8461 | 25.9182 |
| Salonta | city | 46.8025 | 21.6594 |
| Satu Mare | city | 47.7892 | 22.8726 |
| Sebeș | city | 45.9575 | 23.5692 |
| Sfântu Gheorghe | city | 45.8660 | 25.7865 |
| Sibiu | city | 45.7974 | 24.1519 |
| Sighetu Marmației | city | 47.9283 | 23.8916 |
| Sighișoara | city | 46.2202 | 24.7934 |
| Slatina | city | 44.4273 | 24.3705 |
| Slatina | city | 44.4300 | 24.3632 |
| Slobozia | city | 44.5636 | 27.3619 |
| Suceava | city | 47.6470 | 26.2523 |
| Săcele | city | 45.6166 | 25.6910 |
| Tecuci | city | 45.8458 | 27.4291 |
| Tecuci | city | 45.8475 | 27.4257 |
| Timișoara | city | 45.7538 | 21.2258 |
| Toplița | city | 46.9239 | 25.3528 |
| Tulcea | city | 45.1775 | 28.8016 |
| Tulcea | city | 45.1786 | 28.7889 |
| Tulcea | city | 45.1915 | 28.7992 |
| Turda | city | 46.5685 | 23.7854 |
| Turnu Măgurele | city | 43.7518 | 24.8692 |
| Târgoviște | city | 44.9268 | 25.4628 |
| Târgu Jiu | city | 45.0394 | 23.2820 |
| Târgu Jiu | city | 45.0423 | 23.2728 |
| Târgu Mureș | city | 46.5446 | 24.5612 |
| Târgu Secuiesc | city | 46.0007 | 26.1374 |
| Târnăveni | city | 46.3295 | 24.2804 |
| Urziceni | city | 44.7170 | 26.6324 |
| Urziceni | city | 44.7179 | 26.6456 |
| Urziceni | city | 44.7186 | 26.6438 |
| Vaslui | city | 46.6392 | 27.7230 |
| Vaslui | city | 46.6394 | 27.7309 |
| Vatra Dornei | city | 47.3469 | 25.3558 |
| Vulcan | city | 45.3747 | 23.2938 |
| Zalău | city | 47.1819 | 23.0562 |
| Видин | city | 43.9857 | 22.8772 |
| Abrud | town | 46.2747 | 23.0650 |
| Agnita | town | 45.9747 | 24.6234 |
| Aleșd | town | 47.0597 | 22.3974 |
| Amara | town | 44.6174 | 27.3150 |
| Anina | town | 45.0881 | 21.8532 |
| Aninoasa | town | 45.4074 | 23.3164 |
| Ardud | town | 47.6399 | 22.8893 |
| Avrig | town | 45.7257 | 24.3770 |
| Azuga | town | 45.4436 | 25.5699 |
| Azuga | town | 45.4444 | 25.5693 |
| Babadag | town | 44.8924 | 28.7156 |
| Babadag | town | 44.8929 | 28.7211 |
| Baia de Aramă | town | 44.9974 | 22.8152 |
| Baia de Aramă | town | 44.9993 | 22.8108 |
| Baia de Arieș | town | 46.3802 | 23.2812 |
| Baia Sprie | town | 47.6616 | 23.6922 |
| Balș | town | 44.3506 | 24.1000 |
| Balș | town | 44.3511 | 24.0972 |
| Baraolt | town | 46.0752 | 25.5996 |
| Bechet | town | 43.7843 | 23.9574 |
| Beclean | town | 47.1799 | 24.1791 |
| Berbești | town | 44.5171 | 24.0579 |
| Berbești | town | 44.9892 | 23.8690 |
| Berbești | town | 45.0012 | 23.8746 |
| Berești | town | 46.0965 | 27.8862 |
| Berești | town | 46.0984 | 27.8851 |
| Bicaz | town | 46.9109 | 26.0860 |
| Bicaz | town | 46.9112 | 26.0904 |
| Bocșa | town | 45.3782 | 21.7313 |
| Boldești-Scăeni | town | 45.0240 | 26.0323 |
| Boldești-Scăeni | town | 45.0318 | 26.0309 |
| Bolintin-Vale | town | 44.4467 | 25.7602 |
| Bolintin-Vale | town | 44.4485 | 25.7571 |
| Borsec | town | 46.9640 | 25.5609 |
| Borșa | town | 47.6554 | 24.6639 |
| Bragadiru | town | 44.3735 | 25.9805 |
| Breaza | town | 45.1811 | 25.6686 |
| Brezoi | town | 45.3374 | 24.2520 |
| Brezoi | town | 45.3433 | 24.2442 |
| Broșteni | town | 47.2390 | 25.6977 |
| Broșteni | town | 47.2423 | 25.6961 |
| Bucecea | town | 47.7726 | 26.4398 |
| Bucecea | town | 47.7738 | 26.4386 |
| Budești | town | 44.2337 | 26.4660 |
| Budești | town | 44.2374 | 26.4644 |
| Buftea | town | 44.5596 | 25.9460 |
| Buftea | town | 44.5598 | 25.9499 |
| Buhuși | town | 46.7163 | 26.7059 |
| Buhuși | town | 46.7248 | 26.6965 |
| Bumbești-Jiu | town | 45.1711 | 23.3864 |
| Bumbești-Jiu | town | 45.1794 | 23.3798 |
| Buziaș | town | 45.6492 | 21.6043 |
| Bușteni | town | 45.4029 | 25.5378 |
| Bușteni | town | 45.4145 | 25.5353 |
| Băbeni | town | 44.9705 | 24.2251 |
| Băbeni | town | 44.9752 | 24.2341 |
| Băicoi | town | 45.0338 | 25.8628 |
| Băicoi | town | 45.0364 | 25.8692 |
| Băile Govora | town | 45.0792 | 24.1840 |
| Băile Govora | town | 45.0798 | 24.1818 |
| Băile Herculane | town | 44.8785 | 22.4144 |
| Băile Olănești | town | 45.2050 | 24.2419 |
| Băile Tușnad | town | 46.1441 | 25.8588 |
| Bălan | town | 46.6526 | 25.8113 |
| Bălcești | town | 44.6170 | 23.9389 |
| Cajvana | town | 47.7017 | 25.9669 |
| Cavnic | town | 47.6540 | 23.8283 |
| Cehu Silvaniei | town | 47.4111 | 23.1821 |
| Cernavodă | town | 44.3416 | 28.0316 |
| Cernavodă | town | 44.3447 | 28.0374 |
| Chiajna | town | 44.4516 | 25.9895 |
| Chitila | town | 44.5060 | 25.9877 |
| Chișineu-Criș | town | 46.5245 | 21.5166 |
| Ciacova | town | 45.5081 | 21.1286 |
| Cisnădie | town | 45.7168 | 24.1546 |
| Comarnic | town | 45.2419 | 25.6373 |
| Comarnic | town | 45.2428 | 25.6343 |
| Comănești | town | 46.4217 | 26.4380 |
| Copșa Mică | town | 46.1123 | 24.2282 |
| Corabia | town | 43.7748 | 24.5015 |
| Corabia | town | 43.7748 | 24.4948 |
| Costești | town | 44.6620 | 24.8770 |
| Covasna | town | 45.8449 | 26.1693 |
| Cristuru Secuiesc | town | 46.2886 | 25.0305 |
| Cugir | town | 45.8363 | 23.3744 |
| Curtici | town | 46.3445 | 21.3069 |
| Câmpeni | town | 46.3648 | 23.0509 |
| Călan | town | 45.7348 | 22.9972 |
| Călimănești | town | 45.2401 | 24.3413 |
| Căzănești | town | 44.6222 | 27.0108 |
| Căzănești | town | 44.6253 | 27.0088 |
| Darabani | town | 48.1866 | 26.5968 |
| Darabani | town | 48.1952 | 26.5910 |
| Deta | town | 45.3889 | 21.2244 |
| Dolhasca | town | 47.4261 | 26.6111 |
| Dragomirești | town | 47.6666 | 24.2918 |
| Drăgănești-Olt | town | 44.1669 | 24.5247 |
| Drăgănești-Olt | town | 44.1685 | 24.5220 |
| Dumbrăveni | town | 46.2246 | 24.5761 |
| Dăbuleni | town | 43.8008 | 24.0924 |
| Dărmănești | town | 46.3659 | 26.4739 |
| Dărmănești | town | 46.3690 | 26.4705 |
| Eforie Nord | town | 44.0638 | 28.6337 |
| Eforie Sud | town | 44.0272 | 28.6497 |
| Eforie Sud | town | 44.0279 | 28.6504 |
| Elek | town | 46.5294 | 21.2526 |
| Fetești | town | 44.3702 | 27.8359 |
| Fetești | town | 44.4010 | 27.8313 |
| Fieni | town | 45.1299 | 25.4165 |
| Fieni | town | 45.1307 | 25.4196 |
| Fierbinți-Târg | town | 44.6805 | 26.3791 |
| Fierbinți-Târg | town | 44.6825 | 26.3824 |
| Filiași | town | 44.5535 | 23.5201 |
| Filiași | town | 44.5538 | 23.5206 |
| Flămânzi | town | 47.5590 | 26.8946 |
| Flămânzi | town | 47.5652 | 26.8752 |
| Frasin | town | 47.5383 | 25.8000 |
| Fundulea | town | 44.4684 | 26.5097 |
| Făget | town | 45.8558 | 22.1769 |
| Făurei | town | 45.0853 | 27.2713 |
| Geoagiu | town | 45.9207 | 23.1998 |
| Ghimbav | town | 45.6635 | 25.5066 |
| Gura Humorului | town | 47.5537 | 25.8890 |
| Gura Humorului | town | 47.5560 | 25.8862 |
| Găești | town | 44.7175 | 25.3170 |
| Găești | town | 44.7207 | 25.3195 |
| Gătaia | town | 45.4311 | 21.4300 |
| Hațeg | town | 45.6105 | 22.9494 |
| Horezu | town | 45.1454 | 23.9938 |
| Horezu | town | 45.1487 | 23.9867 |
| Huedin | town | 46.8657 | 23.0247 |
| Hârlău | town | 47.4278 | 26.9007 |
| Hârlău | town | 47.4281 | 26.9017 |
| Hârșova | town | 44.6846 | 27.9514 |
| Ianca | town | 45.1343 | 27.4706 |
| Iernut | town | 46.4502 | 24.2307 |
| Ineu | town | 46.4260 | 21.8417 |
| Isaccea | town | 45.2677 | 28.4578 |
| Isaccea | town | 45.2722 | 28.4571 |
| Jibou | town | 47.2604 | 23.2579 |
| Jimbolia | town | 45.7917 | 20.7184 |
| Lehliu-Gară | town | 44.4398 | 26.8515 |
| Lipova | town | 46.0913 | 21.6936 |
| Liteni | town | 47.5197 | 26.5247 |
| Liteni | town | 47.5205 | 26.5283 |
| Liteni | town | 47.5752 | 26.1839 |
| Livada | town | 47.8632 | 23.1212 |
| Luduș | town | 46.4833 | 24.0951 |
| Miercurea Nirajului | town | 46.5343 | 24.7998 |
| Miercurea Sibiului | town | 45.8881 | 23.7936 |
| Mihai Vodă | town | 44.4430 | 25.8182 |
| Mihăilești | town | 44.3173 | 25.9106 |
| Mihăilești | town | 44.3246 | 25.9069 |
| Milișăuți | town | 47.7805 | 26.0056 |
| Milișăuți | town | 47.7906 | 25.9943 |
| Mioveni | town | 44.9459 | 24.9281 |
| Mioveni | town | 44.9568 | 24.9372 |
| Mizil | town | 45.0031 | 26.4438 |
| Moldova Nouă | town | 44.7351 | 21.6658 |
| Murfatlar | town | 44.1743 | 28.4108 |
| Murgeni | town | 46.2018 | 28.0210 |
| Murgeni | town | 46.2038 | 28.0233 |
| Măcin | town | 45.2467 | 28.1383 |
| Măcin | town | 45.2474 | 28.1342 |
| Măgurele | town | 44.3502 | 26.0293 |
| Măgurele | town | 44.3537 | 26.0327 |
| Mărășești | town | 45.8741 | 27.2184 |
| Mărășești | town | 45.8775 | 27.2260 |
| Negrești | town | 46.8347 | 27.4591 |
| Negrești-Oaș | town | 47.8729 | 23.4271 |
| Negru Vodă | town | 43.8165 | 28.2166 |
| Negru Vodă | town | 43.8191 | 28.2186 |
| Nehoiu | town | 45.4183 | 26.3035 |
| Nehoiu | town | 45.4200 | 26.2968 |
| Novaci | town | 45.1724 | 23.6638 |
| Novaci | town | 45.1790 | 23.6728 |
| Novaci | town | 45.1852 | 23.6954 |
| Nucet | town | 46.4869 | 22.5588 |
| Nădlac | town | 46.1667 | 20.7500 |
| Năsăud | town | 47.2829 | 24.4108 |
| Năvodari | town | 44.3212 | 28.6111 |
| Ocna Mureș | town | 46.3814 | 23.8577 |
| Ocna Sibiului | town | 45.8804 | 24.0577 |
| Ocnele Mari | town | 45.0885 | 24.2967 |
| Odobești | town | 45.7596 | 27.0651 |
| Odobești | town | 45.7604 | 27.0702 |
| Oravița | town | 45.0381 | 21.6861 |
| Orșova | town | 44.7235 | 22.3983 |
| Otopeni | town | 44.5508 | 26.0729 |
| Ovidiu | town | 44.2539 | 28.5630 |
| Ovidiu | town | 44.2572 | 28.5611 |
| Oțelu Roșu | town | 45.5198 | 22.3577 |
| Panciu | town | 45.9071 | 27.0899 |
| Panciu | town | 45.9089 | 27.0912 |
| Pantelimon | town | 44.4519 | 26.2036 |
| Pantelimon | town | 44.4553 | 26.2154 |
| Pecica | town | 46.1667 | 21.0667 |
| Petrila | town | 45.4437 | 23.3765 |
| Piatra-Olt | town | 44.3667 | 24.2616 |
| Piatra-Olt | town | 44.3691 | 24.2589 |
| Plopeni | town | 45.0491 | 25.9532 |
| Podu Iloaiei | town | 47.2122 | 27.2737 |
| Podu Iloaiei | town | 47.2137 | 27.2720 |
| Pogoanele | town | 44.9143 | 26.9921 |
| Pogoanele | town | 44.9167 | 26.9921 |
| Popești-Leordeni | town | 44.3795 | 26.1683 |
| Potcoava | town | 44.4745 | 24.6311 |
| Predeal | town | 45.5027 | 25.5762 |
| Pucioasa | town | 45.0736 | 25.4361 |
| Pucioasa | town | 45.0761 | 25.4343 |
| Pâncota | town | 46.3230 | 21.6887 |
| Pătârlagele | town | 45.3207 | 26.3605 |
| Recaș | town | 45.8017 | 21.5094 |
| Rovinari | town | 44.8979 | 23.1631 |
| Roznov | town | 46.8364 | 26.5105 |
| Roznov | town | 46.8389 | 26.5094 |
| Rupea | town | 46.0384 | 25.2207 |
| Râșnov | town | 45.5910 | 25.4656 |
| Răcari | town | 44.6241 | 25.7431 |
| Răcari | town | 44.6249 | 25.7429 |
| Scornicești | town | 44.5857 | 24.5486 |
| Scornicești | town | 44.6009 | 24.5429 |
| Scornicești | town | 44.6012 | 24.5416 |
| Scornicești | town | 44.6179 | 24.5249 |
| Sebiș | town | 46.3734 | 22.1300 |
| Segarcea | town | 44.0930 | 23.7469 |
| Seini | town | 47.7485 | 23.2832 |
| Simeria | town | 45.8475 | 23.0162 |
| Sinaia | town | 45.3455 | 25.5481 |
| Sinaia | town | 45.3460 | 25.5493 |
| Siret | town | 47.9505 | 26.0667 |
| Siret | town | 47.9517 | 26.0693 |
| Slănic | town | 45.2312 | 25.9416 |
| Slănic | town | 45.2358 | 25.9399 |
| Slănic-Moldova | town | 46.2066 | 26.4384 |
| Slănic-Moldova | town | 46.2182 | 26.4623 |
| Solca | town | 47.7000 | 25.8374 |
| Solca | town | 47.7010 | 25.8357 |
| Sovata | town | 46.5972 | 25.0733 |
| Stațiunea Voineasa | town | 45.4172 | 23.9630 |
| Strehaia | town | 44.6225 | 23.1923 |
| Strehaia | town | 44.6231 | 23.1961 |
| Sulina | town | 45.1558 | 29.6550 |
| Sulina | town | 45.1573 | 29.6433 |
| Sângeorgiu de Pădure | town | 46.4314 | 24.8422 |
| Sângeorz-Băi | town | 47.3682 | 24.6742 |
| Sânnicolau Mare | town | 46.0711 | 20.6241 |
| Sântana | town | 46.3458 | 21.5046 |
| Săcueni | town | 47.3567 | 22.0845 |
| Săliște | town | 45.7957 | 23.8846 |
| Săliștea de Sus | town | 47.6586 | 24.3517 |
| Sărmașu | town | 46.7534 | 24.1601 |
| Săveni | town | 47.9563 | 26.8603 |
| Săveni | town | 47.9588 | 26.8573 |
| Techirghiol | town | 44.0544 | 28.5944 |
| Techirghiol | town | 44.0555 | 28.5999 |
| Teiuș | town | 46.2060 | 23.6754 |
| Tismana | town | 45.0419 | 22.9443 |
| Tismana | town | 45.0494 | 22.9465 |
| Tismana | town | 45.0559 | 22.9455 |
| Titu | town | 44.6585 | 25.5697 |
| Titu | town | 44.6623 | 25.5739 |
| Topoloveni | town | 44.8080 | 25.0853 |
| Topoloveni | town | 44.8148 | 25.0839 |
| Turceni | town | 44.6709 | 23.3762 |
| Turceni | town | 44.6808 | 23.3731 |
| Târgu Bujor | town | 45.8702 | 27.9138 |
| Târgu Cărbunești | town | 44.9605 | 23.5102 |
| Târgu Cărbunești | town | 44.9641 | 23.5082 |
| Târgu Frumos | town | 47.2101 | 27.0137 |
| Târgu Frumos | town | 47.2106 | 27.0125 |
| Târgu Lăpuș | town | 47.4535 | 23.8647 |
| Târgu Neamț | town | 47.2064 | 26.3604 |
| Târgu Neamț | town | 47.2098 | 26.3678 |
| Târgu Ocna | town | 46.2766 | 26.6124 |
| Târgu Ocna | town | 46.2798 | 26.6093 |
| Tălmaciu | town | 45.6646 | 24.2659 |
| Tăuții-Măgherăuș | town | 47.6660 | 23.4680 |
| Tășnad | town | 47.4779 | 22.5849 |
| Ulmeni | town | 47.4657 | 23.3005 |
| Ungheni | town | 46.4835 | 24.4574 |
| Uricani | town | 45.3311 | 23.1201 |
| Urlați | town | 44.9915 | 26.2322 |
| Urlați | town | 44.9920 | 26.2327 |
| Valea lui Mihai | town | 47.5171 | 22.1349 |
| Vașcău | town | 46.4707 | 22.4751 |
| Vicovu de Sus | town | 47.9243 | 25.6711 |
| Victoria | town | 45.7287 | 24.7006 |
| Videle | town | 44.2603 | 25.5849 |
| Videle | town | 44.2643 | 25.5534 |
| Videle | town | 44.2652 | 25.5198 |
| Videle | town | 44.2746 | 25.5277 |
| Videle | town | 44.2807 | 25.5254 |
| Vișeu de Sus | town | 47.7100 | 24.4311 |
| Vlăhița | town | 46.3445 | 25.5298 |
| Voluntari | town | 44.4903 | 26.1773 |
| Vânju Mare | town | 44.4250 | 22.8713 |
| Vălenii de Munte | town | 45.1846 | 26.0389 |
| Vălenii de Munte | town | 45.1897 | 26.0393 |
| Zimnicea | town | 43.6542 | 25.3655 |
| Zimnicea | town | 43.6582 | 25.3639 |
| Zlatna | town | 46.1114 | 23.2247 |
| Zărnești | town | 45.5607 | 25.3162 |
| Însurăței | town | 44.9134 | 27.6052 |
| Întorsura Buzăului | town | 45.6751 | 26.0309 |
| Șimleu Silvaniei | town | 47.2305 | 22.7933 |
| Șomcuta Mare | town | 47.5004 | 23.4710 |
| Ștefănești | town | 44.8741 | 24.9552 |
| Ștefănești | town | 44.8751 | 24.9606 |
| Ștefănești | town | 47.7917 | 27.2005 |
| Ștei | town | 46.5358 | 22.4557 |
| Țicleni | town | 44.8837 | 23.3941 |
| Țicleni | town | 44.8853 | 23.3976 |
| Țăndărei | town | 44.6420 | 27.6531 |
| Țăndărei | town | 44.6466 | 27.6502 |
| Велико Градиште | town | 44.7629 | 21.5162 |
| Никопол | town | 43.7071 | 24.8997 |
| Тересва | town | 47.9979 | 23.6996 |
| Тячів | town | 48.0116 | 23.5784 |
| Јаша Томић | town | 45.4466 | 20.8564 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
