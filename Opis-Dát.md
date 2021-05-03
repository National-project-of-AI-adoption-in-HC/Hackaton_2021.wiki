# Základná úloha
Úlohou je odhaliť anomálie v ceste pacienta zdravotným systémom na Slovensku.

# Detail úlohy
Hľadanie anomálii a nezrovnalostí pri predpisovaní liekov k určitým diagnózam, napr. významne časté predpisovanie konkrétnym poskytovateľom zdravotnej starostlivosti (“PZS”, cháp “doktor”), alebo nezvyčajne častí výber lieku od konkrétneho PZS v konkrétnej lekárni, významne odlišná cesta pacienta systémom pri pri predpisovaní liekov u jedného PZS ako u ostatných PZS, anomálie spojené s časovými nezrovnalosťami a podobne. 
Ideálne je určenie anomálie na úrovni aká diagnóza alebo aký výkon je anomálny. Zaujímavé spojitosti, ktoré je možné prechádzať sú spojenie lekáreň vs. lekár alebo spojenie lekár vs. laboratórne vyšetrenie (tzv. Spoločné vyšetrovacie a lekárske zložky alebo SVLZ). Tieto spojitosti sú len príklady a účastníci môžu k úlohe pristúpiť podľa ich vlastného uváženia.

# Dataset
Obsahuje poistencov, ktorí v priebehu rokov 2019 a 2020 dostali alebo im bol podaný aspoň jeden liek z najčastejšie predpisovaných liekov a/alebo jeden z psychotropných liekov. Kategórie liekov boli vybrané nasledovne: 'J07BM01', 'C02KX01', 'L03AX13', 'S01LA04', 'L04AA11', 'B03XA02', 'B01AB05', 'C04AB04', 'L03AB07', 'L01XE01', 'N05', 'N06', 'N07'
Dátový model
Dataset obsahuje 7 tabuliek - Lieky, SVLZ, HOSP, VLDD, VLD, GYN, SAS
Dataset obsahuje 6 číselníkov - Lieky, SDL lieky, Odbornost, Pacient, Vykony, Diagnozy

Ich vzájomné previazanie nájdete nižšie. Ďalej nájdete detailný popis jednotlivých tabuliek a číselníkov.

![Model](https://github.com/National-project-of-AI-adoption-in-HC/Hackaton_2021/blob/main/images/hackathon_model.jpg?raw=true)
 
# Detail tabuliek a číselníkov
## Pacient - číselník (poistenci_ciselnik.csv)
- id: poistenec id
- pohlavie
- vek_skupina: po 5 rokov idú skupiny

## Lieky - číselník (vybrane_lieky_ciselnik.csv)
- id : liek id
- nazov: názov lieku
- atc: anatomicko-terapeuticko-chemický klasifikačný systém pre lieky (viac [info](https://sk.wikipedia.org/wiki/Anatomicko-terapeuticko-chemick%C3%BD_klasifika%C4%8Dn%C3%BD_syst%C3%A9m))

## Katalóg výkonov - číselník (katalog_vykonov.csv)
- kod
- body
- vykon
- poznamka

## Diagnózy - číselník (diagnozy_ciselnik.csv)
- kod
- nazov
- doplnujuce_info

## Odbornosť ambulancie - číselník (odbornost_ambulancia.csv)
- kod
- nazov

## Odbornosť lekára - číselník (odbornost_lekara.csv)
- kod
- nazov

## SDL (štandardná dávka lieku) - číselník (sdl_lieky_ciselnik.csv)
- id : liek id
- sdl: štandardná dávka lieku
 
Poznámka - štandardná dávka lieku je zákonom stanovená, viď [https://www.zakonypreludi.sk/zz/2011-435](Vyhláška č. 435/2011 Z. z.)


## Hospitalizácie s DRG (HOSP.csv)
- cas: obdobie kedy bol poistenec hospitalizovaný v tvare YYYYMM
- pacient: id pacienta 
- datum_prijatie: v  tvare  YYYYMM
- datum_prepustenie: v  tvare  YYYYMM
- pocet_dni: počet dní hospitalizácie
- pzs: id poskytovateľa zdravotnej starostlivosti (PZS)
- odbornost: kód odbornosti z číselníka, pri ktorej bol hospitalizovaný, odbornosť lekárskych pracovníkov určuje viaceré veci v zdravotníctve, napr. aké lieky môže doktor predpisovať (=indikovať) alebo aké výkony môže nahlasovať do zdravotných poisťovní na preplatenie (napr. oftalmológ nemôže vyšetriť pacienta na cukrovku a podobne)
- drg : daný kód DRG
- erv : efektívna relatívna váha hospitalizácie (používa sa pri výpočte DRG)
- hlavna_diagnoza : MCHK diagnóza (hlavná diagnóza pre určenie DRG = diagnosis related group)
- diagnoza_prijatie : diagnóza pri prijatí
- diagnoza_prepustenie: diagnźa pri prepustení

## VLD,VLDD,GYN,SAS súbory
- cas: obdobie kedy bol poistenec u lekára v tvare  YYYYMM
- pacient: poistenec id
- pzs: id poskytovateľa ZS
- lekar: id lekár
- odbornost : kód odbornosti lekára z číselníka
- navsteva: id návštevy , ktorá je rovnaká pre všetky návštevy ak dátum, lekár a poistenec sú v danom riadku rovnaké vtedy je to unikátne číslo návštevy, teda ak poistenec mal rovnaký deň a toho istého lekára urobených viac výkonov berie sa to ako tá istá návšteva
diagnoza: podľa medzinárodnej klasifikácie chorôb, tzv. MCHK diagnóza (viac info)
kodvykon: číslo výkonu z číselnika výkonov
 
## SVLZ (laboratórne vyšetrenia)
- cas: obdobie kedy bol poistenec na laboratórnom vyšetrení v  tvare  YYYYMM
- pacient: poistenec id
- pzs: id poskytovateľa laboratória
- lekar: id lekár laboratória
- odbornost_ambulancia_lab: kód odbornosti lekára laboratória z číselníka
- navsteva: id návštevy laboratória , ktorá je rovnaká pre všetky návštevy ak dátum, lekár a poistenec sú v danom riadku rovnaké vtedy je to unikátne číslo návštevy, teda ak poistenec mal rovnaký deň a toho istého lekára urobených viac výkonov berie sa to ako tá istá návšteva
diagnoza : MCHK diagnóza
- vykon: číslo výkonu laboratória z číselníka výkonov
- pzs_ind_vys: id poskytovateľa zdravotnej starostlivosti (PZS), ktoré posiela na vyšetrenie (cháp lekár, alebo spoločnosť / ambulancia v ktorej lekár pracuje)
- lekar_ind_vys: id lekár indukujúceho laboratórne vyšetrenie

## Lieky
- cas: obdobie podania, vydania produktu
- datum_vydaja: datum podania/vydania produktu
- pacient: poistenec id
- liek: kod lieku z číselníka
- typ  :  AMB– produkt podany na ambulancii, RCP – produkt predpisany cez recept/poukaz a vydaný v lekarni alebo výdajni
pocet_baleni :  počet balení, v pripade A – liekov, kde sa vykazuje základná vykazovaná jednotka (ZVJ), tak je udaj prepocitany na pocet baleni
diagnoza : MCHK diagnóza
- pzs_lekaren:  ak ide o typ = RCP, tak vyplnene id NZ lekarne, výdajne, opravovne.
- pzs_ambulancia:   id ambulancie kde bol produktu podaný pre typ = AMB, pre typ = RCP ide o id predpisucej ambulancie
- odbornost_ambulancia: odbornosť ambulancie kde bol produktu podaný pre typ = AMB, pre typ = RCP ide o odbornosť predpisujúceho poskytovateľa / ambulancie
- lekar:  id lekara, ktory produkt podal pre typ = AMB, pre typ = RCP ide o lekara, ktory produkt predpisal  hash
- pzs_odosielatel: id NZ odosielajucej ambulancie typ = AMB, pre typ = RCP ide o id NZ odporúčajúcej predpis produktu
- lekar_odosielatel: id lekara odposielajuceho pre typ = AMB, pre typ = RCP ide o id lekara odporucajuceho predpis produktu  HASH

Poznámka - chýbajúce hodnoty pri hash
Ak bola v datasete chýbajúca hodnota, tak mal riadok doplnený nasledovné id:
PZS - 14169
Lekar - 15228
