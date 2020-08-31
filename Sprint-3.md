# Sprintplanung (31/07/2020)

> Die unten angegebenen Abhängigkeiten beschreiben Aufgaben, die
> abgeschlossen sein müssen, damit die zugeteilte Aufgabe begonnen
> werden kann. Wenn keine Abhängigkeiten bestehen, muss auch dies protokolliert werden.
> 
> **Aufgabennummerierung:**   A.`Userstory`.`Zielkriterium`.`Aufgabennummer`

### Anwesende Gruppenmitglieder 

#### David Siegmund:
* **A.1.1.1**: Erstellung eines GUI-Fenster zur eingabe der URL ***(Abhängigkeiten: nicht vorhanden)***
* **A.1.1.2**:  Methide zum Überschreiben der Default-URL ***(Abhängigkeiten: A.1.1.1)***
#### Joseph Loic Bisso-Bi-Ela:
* **A.2.2.3**: Datensätze nach Ländern für Tabellen und andere Weiternutzug bereitstellen ***(Abhängigkeit: A.4.1.1)***
* **A.2.2.4**: Datensätze nach Ländern und benutzerdefinierten Kriterien für Graphen und andere Weiternutzung bereitstellen ***(Abhängigkeit: A.3.2.1; A.4.1.1)***
#### Toni Hamann:
* **A.3.2.1**: Erstellung einer Tabelle im neuen Fenster 
* **A.3.3.1**: Einfügensdes Kalenders in die Tabelle 
* **A.3.4.1**: Implementierung einer Methode zur Berechnung eines 7-Tagen-Durchschnitts ***(Abhängigkeit: nicht vorhanden)***
#### Klemens Körnig:
* **A.4.3.1**: Implementierung der Graphen ***(Abhängigkeiten: nicht vorhanden)***
* **A.4.3.2**: Anpassungen der Skalierung der Graphen ***(Abhängigkeiten: A.4.3.1)***
* **A.4.3.3**: Aktualisierung der UI für Graphen, BarChart, Tabelle ***(Abhängigkeit: A.4.3.1)***
* **A.4.2.4**: BarChart geteilt auf zwei Tabs für Infizierte und Tode ***(Abhängigkeit: A.4.2.1, A.4.2.2, A.4.2.3)***
* **A.4.4.1**: Erstellung einer Methode zur Darstellung für Infizierte pro 100.000 Einwohner ***(Abhängigkeiten: nicht vorhanden)***


***

***

# Sprintabschluss-Meeting  (31/08/2020)
> Bei abgeschlossenen Aufgaben, Zielkriterien und User-Stories muss die Revisionsnummer angegeben werden, mit der die Aufgabe, das Zielkriterium oder die User-Story abgeschlossen wurde.
> 
> Wenn ein Zielkriterium im aktuellen Sprint abgeschlossen wurde, können die diesem Zielkriterium zugeordneten Aufgaben weggelassen werden. Ist das Zielkriterium nicht abgeschlossen muss der Status der einzelnen Aufgaben hier aufgeführt werden. Im folgenden Sprint kann bei bereits abgeschlossenen Zielkriterien die Revisionsnummer weggelassen werden.
> 
> Der Projektstatus muss immer alle User-Stories und Zielkriterien umfassen.
> 
> Im Sprintabschluss müssen alle geplanten Aufgaben repräsentiert sein - entweder die Aufgabe direkt oder durch das abgeschlossene dazugehörige Zielkriterium.

### Anwesende Gruppenmitglieder 
 1. David Siegmund
 2. Bisso-Bi-Ela Joseph Loic
 3. Toni Hamann
 4. Klemens Köring

## Projektstatus
### User-Story 1 - [in Bearbeitung]
* **Z.1** [abgeschlossen]   
    * **A.1.1.1**: Erstellung eines GUI-Fenster zur eingabe der URL ***(Abhängigkeiten: nicht vorhanden)***
    * **A.1.1.2**:  Methide zum Überschreiben der Default-URL ***(Abhängigkeiten: A.1.1.1)***

### User-Story 2 - [abgeschlossen]
* **Z.2.1: Heruntergeladene Datenbank reduziert** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/b80ff9d4d679dac7745ff416c6bf7120288e8d77#diff-40a01c0c61aea180550ccb8592c7ec84R29-R106)
* **Z.2.2: Reduzierte Datenbank im Programm** Abgeschlossen
  * **A.2.2.1: Zugriff:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/476e2aa91b69ea441e6cef676727a7ee9fd264a5#diff-d6b9503015a0289e680c1d7e1ff6b35f)
  * **A.2.2.2: Back-up Datenbank:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/d911c94e8dfea1fc14054723b9486396eb4f88d2#diff-d6b9503015a0289e680c1d7e1ff6b35f)
  * **A.2.2.3: Datensätzen nach Ländern:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/d9f0942c3bf6fdb95890473ee4c31c75af82dd4f#diff-77a949db343b7994df416883133275f1)
  * **A.2.2.4: Benutzerdefinierte Datensätze:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/68e0578f50bce12ce4e2cd9e40ef50bdad45af3c#diff-77a949db343b7994df416883133275f1R60-R153)
* **Z.2.3: Synchronisieren** Abgeschlossen
  * **A.2.3.1: Auto-Synchronisieren** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/222fbbeed92ad481a8980cf4076d01ba91dd5806#diff-585cfecf0ce15ac75be3038e77e65611R25)
  * **A.2.3.2: Manuelles Synchronisieren** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/a117d6f527e1d80672d22d8661e0842298397d20#diff-40a01c0c61aea180550ccb8592c7ec84R384-R389)
* **Z.2.4: Datenbankvorschau** [abgeschlossen](a4b65800a9b4ce1a3ec06672522394404ffc0637)


## Projektstatus
### User-Story 3 - [abgeschlossen]
* **Z.3.2** [abgeschlossen]
    * **A.3.2.1**: Erstellung einer Tabelle im neuen Fenster [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/9f316802eb92fa451734d7eeadaaa4bae11f76ad)
* **Z.3.3** [abgeschlossen]
    * **A.3.3.1**: Einfügensdes Kalenders in die Tabelle [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/8137677cb95354792cc286c562f2811c30c23617)
* **Z.3.4** [abgeschlossen]
    * **A.3.4.1**: Implementierung einer Methode zur Berechnung eines 7-Tagen-Durchschnitts [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/b14c588b9893b449d5e226432abb9fd715ec5232)

## Projektstatus
### User-Story 4 - [abgeschlossen]
* **Z.4.2** [abgeschlossen]
    * **A.4.2.4: BarChart geteilt auf zwei Tabs für Infizierte und Tode** [abgeschlossen] (https://github.com/TUBSAPISS2020/pm-starlink/commit/687e26bf3838594d87ea887131b15cc2a54e9933)
* **Z.4.3** [abgeschlossen] 
    * **A.4.3.1: Implementierung der Graphen** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/b95b2c14f16c9de71b953456d49aac6bc762f818)
    * **A.4.3.2: Anpassungen der Skalierung der Graphen* [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/d050613fece3fa6b73e4582dccd429fb23f9f59b)
    * **A.4.3.3: Aktualisierung der UI für Graphen, BarChart, Tabelle** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/b95b2c14f16c9de71b953456d49aac6bc762f818)
* **Z.4.4** [abgeschlossen]
    * **A.4.4.1: Erstellung einer Methode zur Darstellung für Infizierte pro 100.000 Einwohner** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/fd6b1f2b3a4544c2b91abb97b4e8777913acf40f)


## Retrospektive
Gute Zusammenarbeit der Gruppe. Jeder war an den vorher vereinbarten Terminen anwesend.