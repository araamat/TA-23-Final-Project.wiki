**Andrus Raamatu TA-23-Final-Project wiki!**

* 15/11/2024 Githubi projekti loomine.

**Võimalikud lõputöö teemad**:

## Variant A

**Luua rakendus, kus lapsevanemavad saavad leida ja luua uusi kohti, kust saab mugavalt vahetada lapse mähet (nt. olemas mähkimislaud jne).**

**Miks see idee sündis?** Sain hiljuti uuesti lapsevanemaks ja on vaja regulaarselt sõita Kuressaare-Võru vahet.

Luua rakendus, kus lapsevanemavad saavad näha ja lisada kohti kaardile, kus saab mugavalt vahetada lapse mähet (nt. olemas mähkimislaud jne).
See on suurepärane idee! Selline rakendus võib olla väga kasulik lapsevanematele, et leida mugavad ja sobilikud kohad, kus vahetada lapse mähet. Siin on mõned sammud ja funktsioonid, mida kaaluda rakenduse loomisel:

**Põhifunktsioonid:**
1. Kasutajakonto loomine:
* Kasutajad saavad luua konto, et logida sisse ja hallata oma eelistusi, kuid peab töötama ka ilma kasutajakontota!
Nice-to-have:
* Sotsiaalmeedia või e-posti kaudu sisse logimise võimalus.

2. Kaardivaade:
* Google Maps või OpenStreetMap integratsioon, et kuvada kaardil mähkimiskohtade asukohti.
* Võimalus näha lähedal asuvaid mähkimislaudu ja -ruume.

3. Kohtade lisamine ja ülevaatamine:
* Kasutajad saavad lisada uusi kohti koos kirjelduste ja piltidega.
Nice-to-have:
* Võimalus jätta ülevaateid ja hinnanguid, et teised kasutajad saaksid infot kohtade kvaliteedi kohta.

4.Filtreerimine ja otsing:
* Kohtade filtreerimine erinevate kriteeriumide alusel, nt. ligipääsetavus, hügieen, asukoha mugavus.
* Kiire otsinguvõimalus konkreetsete kohtade leidmiseks.

5.Teated ja hoiatused:
* Teavitused, kui kasutaja on lähedal heakskiidetud mähkimiskohale.
* Teavitused uuendustest ja uutest ülevaadetest.

## Variant B

**Luua leht, kus GTFS importimisel on kergelt võimalik leida konkreetse liini kohta kõikide txt failides olevad kirjed selle liini kohta.**

**Miks see idee?** Täna kasutame selleks excelit, kus kopeerime erinevate .txt failide sisu ja "text to Columnsi abil lööme read laiali ja siis hakkame õiged asju välja sorteerima.

**Põhifunktsioonid:**

1.Andmete importimine:
* Võimalus laadida üles GTFS zip-fail, mis sisaldab kõiki vajalikud .txt faile (nt. routes.txt, trips.txt, stops.txt, stop_times.txt jne).

2. Andmete töötlemine ja säilitamine:

* Laaditud andmete töötlemine ja salvestamine andmebaasi.

3. Andmete kuvamine ja filtreerimine:

* Kasutajaliides, mis võimaldab valida konkreetse liini (route_id) ja kuvada kõik sellega seotud kirjed erinevates .txt failides.

![image](https://github.com/user-attachments/assets/e947ff20-c114-4a87-94db-49f11ef9231c)

## Otsus 28/11/2024

Edasi minna variant B-ga ehk lihtsustada enda tööd ja GTFS-st arusaamist.