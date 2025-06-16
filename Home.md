# Normalisierung

These: 20% der Daten in Unternehmen werden in Excel verwendet.

## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel?

* Mt Lese-und Schreibrechten kann der Zugriff in Datenbanken gesteuert werden.
* Datenbanken können viel größere Datenmengen effizienter verwalten. Excel ist begrenzt und wird ggfs. langsam.
* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich. 
* In excel sind die Daten u.u.redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden und sich dadurch evtl. widersprechen.

Beispiel zur Redundanz in Excel:
```
| Vorname | Nachname | PLZ   | Ort    |
| Pit     | Kiff     | 46325 | Borken |
| Till    | Muster   | 46325 | Borken |
```
In der Beispieltabelle widersprechen sich die Postleitzahlen. Es ist unklar, welche Postleitzahl richtig ist. In Datenbanken werden Daten widerspruchsfrei gespeichert.

## Wie speichern wir Daten in einer Datenbank so ab, dass die Fehler oben vermieden werden?

### Beispiel CD-Sammlung
![image](https://github.com/user-attachments/assets/866a1a20-3570-4cd9-ad80-5c95cf431f0e)

## Die Daten werden nun schrittweise für die Datenbank aufbereitet.

1. Die Daten werden in die erste Normalform (1NF) gebracht
2. Die Daten werden in die zweite Normalform (2NF) gebracht
3. Die Daten werden in die dritte Normalform (3NF) gebracht

Es gilt: 
Eine Tabelle ist in 3NF, wenn sie die Forderungen der 3NF erfüllt und bereits in der 2NF ist
Eine Tabelle ist in 2NF, wenn sie die Forderungen der 2NF erfüllt und bereits in der 1NF ist.

## Forderungen der 1NF nach Codd

* Keine mehrfach vorkommenden Spalten
* Jede Zeile muss eindeutig identifizierbar ein. Das geschieht durch einen Primärschlüssel.
* Werte in Spalten müssen atomar sein. D.h. nicht weiter teilbar
* Keine Listen oder Tabellen oder Aufzählungen in einer Zelle, keine mehrfach vorkommenden Spalten

### Wir bringen die CD-Sammlung in Schritt nach 1NF


```

Künstlername, Geburtsdatum, CDTitel, Label , LandKürzel, Land, Liedname, Spieldauer
```
