# Interne Aspekte und Besonderheiten

1. Es kann vorkommen, dass der die HOPS - API nicht verfügbar ist. Dann werden Kopien der Daten als Quelle genutzt.  Diese lokalen Datensätze werden nicht automatich geupdated.
2. Der HOPS Import findet immer zum Start des Services statt.
3. Das Modul Praxisprojekt existiert 2 mal in der Modultabelle mit den Kürzeln 1384 und 2318. Der wesentlicher unterschied ist, dass das Modul 1384 in der Zwischentabelle das Attribut ZUORDNUNG_CURRICULUM mit dem Wert Praxis-/Forschungsbezug hat und das Modul 2318 das Attribut ZUORDNUNG_CURRICULUM mit dem Wert Vertiefung bzw. Spezialisierung hat. Bezogen auf das Hops, wurde ermittelt, dass nur das Modul 2318 verwendet wird. Es gibt keinen anderen sinnhaften Unterschied. Daher wird Das Modul 1384 explizit herausgefiltert wrid beim import.
4. Die aus dem Hops importierten Ressourcen besitzen ein Mapping zu den Hops Ressourcen. Hops Id zu Ressourcen ID

