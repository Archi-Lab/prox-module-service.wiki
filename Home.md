# Module Service

Dieser Service ist Teil von dem System [Prox](https://github.com/Archi-Lab/prox-documentation/wiki).



Service Name: module-service

Dieser Service hat 2 Aufgaben

1. Importieren und Säubern der HOPS-Moduldaten aus dem HOPS Service der TH Köln
2. Bereitstellen von Moduldaten

Dieser Service importiert die HOPS Moduldaten, bereinigt diese und transformiert sie in die domänenspezifische Form, vergleicht diese mit den bereits abgespeicherten Daten.
Neue Daten werden dem System hinzugefügt. Bereits existierende Datensätze werden modifiziert.
Bei jedem Neustart des Services findet der Datenimport statt.

Dieser Service stellt Daten der Typen: Module und StudyCourse bereit. Diese können per REST Schnittstelle abgefragt werden. Hierbei wird der HAL Standart eingehalten.

## Interaktionsmöglichkeiten

Dieser Service stellt Ressourcen bereit. Diese können abgefragt werden. Weitere Interaktionen sind nicht möglich.



