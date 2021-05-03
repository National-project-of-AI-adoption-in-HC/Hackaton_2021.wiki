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
