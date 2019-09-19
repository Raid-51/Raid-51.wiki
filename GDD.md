# Raid 51

## Hrólfur Gylfason og Mikael Andri Ingason

### Tækniskólinn - Tölvubraut - 2019 - FORR3FL05EU

![Mynd af leik](https://cdn.discordapp.com/attachments/566806197815214110/624237406127915009/DSC_0757.JPG)

## Leikjarhönnun

### Yfirlit

Þú brýst inn í Area 51 og hleypir öllum geimverunum út
sem er haldið þar inni.

### Spilun

Markmið leiksins er að brjótast inn í Area 51 og bjarga
geimverunum sem er verið að halda þar, á leiðinni munu verðir á ákveðni
braut sem fara til spilarans og skjóta hann ef þeir sjá hann. Á leiðinni
verða líka öryggismyndavélar og ef þær sjá spilarann senda þær vörð úr
næstu hurð sem kemur og reynir að drepa spilarann, það sem gerir þetta
aðeins erfiðara verður líka að það verða læst hlið og hurðar á leiðinni
sem spilarinn þarf að finna lykla að. Spilarinn getur fundið vopn og
verkfæri á leiðinni inn til að hjálpa sér í markmiði hans.

### Hugarástand

Spilaranum á að líða eins og hann sé ekki jafn sterkur
og verðirnir, þeir eru vel vopnaðir og í brynjum á meðan spilarinn er
bara í stuttermabol, mögulega með skammbyssu, spilarinn verður þess
vegna líklega mjög stressaður þegar verðir taka eftir honum eða byrja að
elta spilarann.

## Tæknilegt

### Skjáir

1.  Byrjunarskjár

    1.  Stillingar

    2.  Spila takki

2.  Leikur

    1.  Objectives

    2.  Pása

        1.  Stillingar

        2.  Hætta leik

3.  Lokaskjár

    1.  Spila aftur

    2.  Hætta leik



### Stýring

Spilarinn notar mús og lyklaborð. Það verða lykilkort
til að opna hurðir þar sem geimverurnar eru, spilarinn þarf að finna það
til að geta komist inn og bjargað geimverunum.

### Virkni

Spilarinn mun geta tekið upp allskonar hluti sem hann
finnur á leiðinni og geta geymt þá í 3-4 inventory rifum (slots). Það
verða myndavélar sem snúast rólega og ef spilarinn er séður af þeim þá
kemur vörður úr nálægri hurð.

## Veraldarhönnun

### Þema

1.  Eyðimörk

    1.  Skap (mood)

        1.  Kvöld, rólegt

    2.  Hlutir

        1.  Umhverfi

            1.  Steinar

            2.  Sandur

        2.  Notanlegir hlutir

            1.  Vírklippur til þess að opna girðinguna

2.  Herstöð

    1.  Skap (mood)

        1.  Kvöld, stressandi

    2.  Hlutir

        1.  Umhverfi

            1.  Gaddagirðing í kringum

            2.  Herskýli

            3.  Skriðdrekar

            4.  Tunnur / box

        2.  Notanlegir hlutir

            1.  Hlutir til að taka

                1.  Byssa

                2.  Skot (ammo)

                3.  Lykilkort

            2.  Hlutir til að nota

                1.  Hurðir

                2.  Lyftur

## Leikjaflæði

1.  Spilarinn byrjar í eyðimörkinni fyrir utan Area 51.

2.  Hann þarf að finna vírklippur til að klippa í gegnum girðinguna.

3.  Það eru verðir og myndavélar út um allt og spilarinn þarf að komast inn í byggingarnar þar sem geimverurnar eru geymdar.

4.  Hurðar eru læstar og spilarinn þarf að stela lyklakortum til að komast inn.

5.  Þegar spilarinn kemst inn þá þarf hann að frelsa geimverurnar.

6.  Þegar þær sleppa þá hlaupa þær út og verða teknar af geimskipum í burtu.

7.  Þegar spilarinn er búinn að frelsa allar geimverurnar þá þarf hann að kveikja á sprengju.

8.  Um leið og sprengjan fer í gang þá þarf spilarinn að hlaupa út (eða keyra skriðdreka út) til að deyja ekki.

9.  Leik lokið!

## Þróun

### Derived Classes / Component Compositions

1.  Player

2.  NPC

    1.  Enemy

        1.  Guard

        2.  Doctor

    2.  Other

        1.  Alien

3.  Object

    1.  Interactable

        1.  Pickup

            1.  Gun

            2.  Ammo

            3.  Boltcutter

            4.  Keycard

            5.  Gravitygun

            6.  Portalgun

        2.  Door

        3.  Elevator

4.  Obstacle

    1.  Fence

    2.  Camera

    3.  Door

## Grafík

Stíl eiginleikar (style attributes)

Leikurinn verður í eyðimörk svo að það verður mikið af
gylltum sand og mikið af dökkum litum í herstöðinni, síðan eru fjöll í
kring.



Leikurinn verður í raunverulegum stíl.



Hlutir sem er hægt að nota munu glóa og það birtist
texti sem segir spilaranum hvað hann getur gert með hlutinn, spilarinn
verður leiddur í gegnum leikinn með litlum markmiðum (objectives), t.d.
Farðu til \[staðsetningu\] og náðu í lyklakortið, farðu til
\[staðsetningu\] að hliðinu. Til að spilarinn viti að hann hefur verið
séður þá breytist tónlistin og hliðar skjásins verða dekkri til að auka
stressið, þegar spilarinn er skotinn mun það sama gerast nema skjárinn
verður rauður í staðinn.





### Grafík sem þarf

1.  Persónur

    1.  Spilari

    2.  Verðir

    3.  Geimverur

    4.  Doktor

2.  Umhverfi

    1.  Eyðimörk

        1.  Steinar

        2.  Fjöll

    2.  Herskýli

        1.  Gaddagirðing

        2.  Braggar

        3.  Skriðdrekar / bílar

        4.  Tunnur

        5.  Herbergi

            1.  Lyfta

            2.  Skurðarborð

            3.  Fangaklefar

            4.  Stólar

            5.  Hilla

3.  Upptakanlegt (Pickupables)

    1.  Skammbyssa

    2.  Skot

    3.  Vírklippur

    4.  Lykilkort

    5.  Portal byssa

    6.  Gravity byssa

## Hljóð/Tónlist

### Stíl eiginleikar (style attributes)

Tónlistin á að vera með gítar og trommum. Hún byrjar
róleg en þegar spilarinn fer inn í herstöðina þá verður tónlistin meira
stressandi. Í lok leiksins verður tónlistin meira stressandi þegar
sprengjan fer í gang, tónlist verður líka meira spennandi þegar
spilarinn er spottaður. Þegar leikurinn er búinn þá kemur ánægjuleg
action tónlist



“Sound effect-in” verða raunveruleg svo að þau verða
ekki hávær en samt alveg nóg til að sýna spilaranum að hann sé t.d.
búinn að klára þolið sitt eftir að hafa hlaupið.





### Hljóð sem þarf

1.  Hljóðbrellur (effects)

    1.  Lyfta komin

    2.  Fótspor

    3.  Hopp

    4.  Klipp

    5.  Taka upp hluti

    6.  Verðir

        1.  Viðvörun

        2.  Meiddist

        3.  Deyr

    7.  Byssa

        1.  Skot

        2.  Endurhlöðun

    8.  Hurð

        1.  Opnast

        2.  Lokast

        3.  Píp fyrir lyklakortið

2.  Endurgjöf (feedback frá character)

    1.  Andardráttur (þegar spilarinn er búinn að
        > hlaupa)

    2.  Nöldur (þegar spilarinn meiðir sig)

    3.  Öskur (þegar spilarinn deyr)

### Tónlist sem þarf

1.  Róleg tónlist (í eyðimörkinni)

2.  Stressandi tónlist (inni í Area 51)

3.  Stressandi action tónlist (þegar maður er spottaður og þegar bomban er farinn í gang)

4.  Ánægjuleg action tónlist (þegar maður vinnur)

## Áætlun

1.  Búa til persónurnar

    1.  persónur

        1.  Player

        2.  Guard

        3.  Alien

2.  Eðlisfræði (Physics), AI og animations

    1.  Spilari

        1.  Hreyfing

        2.  Líf og þol

        3.  Vasar (inventory)

    2.  Verðir

        1.  Leiðarpunktar

        2.  Sjón

        3.  Koma úr hurðum

    3.  Geimvera

        1.  Hleypur út

3.  Mechanics

    1.  Geta tekið upp hluti

    2.  Geta notað hluti

        1.  Opnað grindverk með vírklippum

        2.  Skotið úr byssu

        3.  Opnað dyr

4.  Búa til umhverfi

    1.  Eyðimörk

    2.  Area 51 herstöð

        1.  Herbergi undir herskýli

        2.  Gera mixed lighting

5.  Aðrir hlutir

    1.  Myndavélar

    2.  Objectives

    3.  Post processing / lighting

6.  Tónlist og hljóð

1.  Skjáir

    1.  Byrjunarskjár

    2.  Pásuskjár

    3.  Stillingarskjár

    4.  Lokaskjár

2.  Lok leiksins

    1.  Hægt er að kveikja á bombu

    2.  Skriðdreki sem er hægt að keyra?

3.  Bæta við mismunandi erfiðleikastigum

4.  Annað

    1.  Kort?

    2.  Stækka eyðimörk

    3.  Bæta við meiri hlutum

    4.  Cutscenes
