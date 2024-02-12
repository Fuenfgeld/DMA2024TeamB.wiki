##  ALlgemeines
Die einzelen Schritte dieses Projektes wurden mit verschiedener Software und in der Programmiersprache <a href="https://www.python.org/" rel="nofollow">Python</a> sowie mit SQL Commands durchgeführt. 

Die gemeinsame Arbeitsumgebung für die Entwicklung und Versionierung der Codes erfolgte über das [GitHub-System](https://github.com/Fuenfgeld/DMA2024TeamB/tree/main) mithilfe von Branches und push und pull Requests via GitHub Desktop Client.

Als Entwicklungsumgebung diente [Google Colaboratory](https://colab.research.google.com/), eine Google Cloud Lösung. Im Rahmen der Google Cloud Lösungen werden sämtliche Serverstrukturen inklusive Hardware, sowie Back-up Lösungen zur Verfügung gestellt. 

Im Folgenden finden Sie eine differenzierte Auflistung und Beschreibung.

## Verwaltung und Verarbeitung der Rohdaten
Die Rohdaten für das Projekt wurden im öffentlichen GitHub Repository dieser Projektgruppe, [DMA2024TeamB](https://github.com/Fuenfgeld/DMA2024TeamB/tree/main) im [Ordner Daten/Quelldaten](https://github.com/Fuenfgeld/DMA2024TeamB/tree/main/Daten/Quellendaten), sowie in einer geteilten Google Drive Ablage
gespeichert und sind über GitHub frei zugänglich. Weshalb es unbedenklich ist diese Daten öffentlich zu teilen, können der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung) entnommen werden.

Die Rohdaten werden im Skript ["teamb_import_csv_into_sql.ipynb"](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/teamb_import_csv_into_sql.ipynb) weiter verabeitet. Als Datenbankmanagementsystem wurde [sqlite](https://www.sqlite.org/index.html) in der Version 3.45.1 verwendet. 

## Pakete und unterstützende Software
Zum Zeitpunkt des Projekts wurde die Programmiersprache [Python](https://www.python.org/) in der Version 3.10.12 verwendet. Die genutzten Python-Pakete und die Python-Version sind in der nachfolgenden Tabelle gelistet:

|Paket 	|Version 	|Verwendung|
|---      |---       |---   |
|sqlite3 	|3.45.1	| Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)|
|pandas 	|1.5.3 	| Datenanalyse, Data Wrangling, Einlesen von csv-Dateien|
|pandasql       |na    | Python-Bibliothek, die eine SQL-Schnittstelle für Pandas-DataFrames bereitstellt|
|google.colab 	|na	| Zum Mounten von Google-Drive-Ordnern und Verzeichnissen|
|matplotlib     |3.7.1   | Graphische Darstellung von Ergebnissen|
|numpy          |1.23.5   | Datenverarbeitung außerhalb SQLite|
|seaborn        |0.12.2    | Graphische Darstellung von Ergebnissen

