# Sprintplanung (24/06/2020)

> Die unten angegebenen Abhängigkeiten beschreiben Aufgaben, die
> abgeschlossen sein müssen, damit die zugeteilte Aufgabe begonnen
> werden kann. Wenn keine Abhängigkeiten bestehen, muss auch dies protokolliert werden.
> 
> **Aufgabennummerierung:**   A.`Userstory`.`Zielkriterium`.`Aufgabennummer`

### Anwesende Gruppenmitglieder 

#### David Siegmund:
* **A.1.2.1**: HTTP-Downloader implemetieren ***(Abhängigkeiten: nicht vorhanden)***
* **A.1.2.2**: Download-Button im Hauptfenster zum Starten des Downloaders ***(Abhängigkeiten: A.1.2.1)***
* **A.1.4.1**: Jüngstes Datum wird aus dem Datensatz ausgelesen ***(Abhängigkeiten: A.1.2.1)***
* **A.1.4.2**: Label mit letztem Stand wird im MainWindow angezeigt ***(Abhängigkeiten: A.1.4.1)***
#### Joseph Loic Bisso-Bi-Ela:
* **A.2.1.1**: Zugriff auf die heruntergeladene Datenbank ermöglichen ***(Abhängigkeiten: A.1.2.1)***
* **A.2.1.2**: Heruntergeladene Datenabank auf die nötigen Daten reduzieren ***(Abhängigkeiten: A.1.2.1)***
* **A.2.2.1**: Zu- und Eingriff auf die reduzierte Datenbank ermöglichen ***(Abhängigkeiten: nicht vorhanden)***
* **A.2.3.1**: Reduzierte Datenbank nach jedem Programm start auf den Stand des heruntergeladenen Datenbank bringen ***(Abhängigkeiten: A1.2.1)***
#### Toni Hamann:
* **A.3.1.1**: Erstellung einer Übersichtskarte ***(Abhängigkeiten: nicht vorhanden)***
* **A.3.1.2**: Erstellung der Buttons und Dateien für alle Länder ***(Abhängigkeiten: A.3.1.1)***
#### Klemens Körnig:
* **A.4.2.1**: Erstellung eines BarChart-Rohlings ***(Abhängigkeiten: nicht vorhanden)***
* **A.4.2.2**: Intergreieren der BarChart in jede Länderdatei ***(Abhängigkeiten: A.4.2.1)***


***

***

# Sprintabschluss-Meeting  (22/07/2020)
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
 4. Klemens Körnig

## Projektstatus
### User-Story 1 - [in Bearbeitung]
* **Z.1.2** [abgeschlossen]
    * **A.1.2.1: HTTP-Downloader implemetieren**  [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/4faeac3a2b5a921168e35581cb8a7f34f97f5635)
    * **A.1.2.2**: Download-Button im Hauptfenster zum Starten des Downloaders [abgschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/38cbb7d1f5ec7df1a95aed154893befe952632df)
* **Z.1.4** 
    * **A.1.4.1: Jüngstes Datum wird aus dem Datensatz ausgelesen** [abgschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/38cbb7d1f5ec7df1a95aed154893befe952632df)
    * **A.1.4.2: Label mit letztem Stand wird im MainWindow angezeigt** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/38cbb7d1f5ec7df1a95aed154893befe952632df)
* **Z.1.2** [nicht begonnen]
* **Z.1.3** [nicht begonnen]



### User-Story 2 - [in Bearbeitung]
* **Z.2.1 Heruntergeladene Datenbank reduziert:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/b80ff9d4d679dac7745ff416c6bf7120288e8d77#diff-40a01c0c61aea180550ccb8592c7ec84R29-R106)
* **Z.2.2** [in Bearbeitung]
  * **A.2.2.1: Zugriff auf reduzierte Datenbank:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/476e2aa91b69ea441e6cef676727a7ee9fd264a5#diff-d6b9503015a0289e680c1d7e1ff6b35f)
* **Z.2.3** [in Bearbeitung]
  * **A2.3.1 Auto-Sychronisieren:** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/222fbbeed92ad481a8980cf4076d01ba91dd5806#diff-585cfecf0ce15ac75be3038e77e65611R25)
* **Z.2.4** [in Bearbeitung]


### User-Story 3 - [in Bearbeitung]
* **Z.3.1: Erstellung einer interaktiven geographischen Übersichtskarte** [abgeschlossen]
    * **A.3.1.1: Erstellung einer Übersichtskarte** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/7c984ce11c43e41e222e9b2de674e32a6f6c72e0)
    * **A.3.1.2: Erstellung der Buttons und Dateien für alle Länder** [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/ae7527ad90c71cde44ecabbfa6b382376ebb5443)
* **Z.3.2** [in Bearbeitung] 
* **Z.3.3** [in Bearbeitung]
* **Z.3.4** [in Bearbeitung]

### User-Story 4 - [in Bearbeitung]
* **Z.4.2: Erstellung einer BarChart**  [in Bearbeitung]
    * **A.4.2.1: Ersellung einer BarChart-Rohlings**  [abgeschlossen](https://github.com/TUBSAPISS2020/pm-starlink/commit/e5a66ba084f000afe49deb15ea67a4e81e9f7c10)
    * **A.4.2.2: Intergreieren der BarChart in jede Länderdatei**  [in Bearbeitung]
* **Z.4.1** [in Bearbeitung]
* **Z.4.3** [in Bearbeitung]
* **Z.4.4** [in Bearbeitung]

### Weitere Aufgaben
* **A.1.2.0: Evaluation verschiedener Datenquellen: Screenscraping, Dateidownload**
* **A.1.2.0: Finden einer vertrauenswürdigen Datenquelle**
* **A.2.2.0: UI für Aktionen auf die Datenbankerstellen**
* **A.2.4.0: UI für den tabellirsichen Vorschau von Datensätzen aus Datenbank erstellen**


## Retrospektive 
* gute Zusammenarbeit 
* kreative Ansätze und äußerst hilfbereit bei Lösungsansätzen 
* US1: Große Abhängigkeit vom Erfolg der Implementierung der Downloader-Funktion. Probleme bei der Implementierung haben andere Entwicklungen aufgehalten