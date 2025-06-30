Bringe das Zeugnis schrittweise nach 3NF:

![image](https://github.com/user-attachments/assets/7c72fdd0-54bb-41a4-bc54-34c8f60047a3)


Vorgehen: Alle Attribute werden gesammelt:

## Bringe die Tabelle nach 1NF!
```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_,_Halbjahr_, _Geburtsdatum_, 
Geburtsort, Beruf, Fachklasse, Fehlstd, UnentschFehlstd, Noten, Zeugnisdatum, Bestanden, 
Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```


## Bringe die Tabelle nach 2NF!
```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_,_Halbjahr_, _Geburtsdatum_,
Beruf, Fachklasse, Fehlstd, UnentschFehlstd, Noten, Zeugnisdatum, Bestanden, 
Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

Student (_Nachname_,_Vorname_,_Geburtsdatum_, Geburtsort)
```
