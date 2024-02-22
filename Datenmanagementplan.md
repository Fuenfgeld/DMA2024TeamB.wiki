# Administrative Daten

|          | Übersicht |
| ---      | ---       |
| Projektname  | DMA2024TeamB | 
| Projekttitel | **PRECISE-BC**: Probing Quality of Life Changes in Breast Cancer Patients with and without Comorbidities |
| Projektbeschreibung | Retrospektive Studie, die sich der umfassenden Analyse der Auswirkungen von Brustkrebs auf die Lebensqualität (QoL) widmet, unter Nutzung eines synthetisch hergestellten Datensatz. -> [Projektoutline und Studienziele](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Projektoutline-und-Studienziele)|
| Projektlaufzeit | 15.01.2024 / 22.02.2024 |
| Projektrahmen | Projektarbeit im Modul Datenmanagement und Archivierung im Umfeld der Forschung [(BIDS-Masterstudiengang, Hochschule Mannheim)](https://www.master-bids.hs-mannheim.de/) |
| Finanzierung | Eigenfinanzierung | 
| Zuständige Ethikkommission | N/A | 

# Verantwortlichkeit

| Rolle | Name |
| -- | -- |
| Projektleiter | Maximilian Fünfgeld | 
| Forscherin, Datenmanagerin | Martina Haberecker | 
| Forscherin, Datenmanagerin | Hanna Hübner |
| Forscherin, Datenmanagerin | Dorothea Lange |
| Forscher, Datenmanager | Moritz Milewski |


# Datenmanagement
## 1. Datenerhebung

### A. Beschreibung der Forschungsdaten

Die **Datengrundlage** des Projekts ist einer von [Synthea](https://github.com/synthetichealth/synthea) generierter Datensatz aus synthetischen Patientendaten. Synthea ist eine Open-Source-Softwareplattform, die für die Generierung von synthetischen Patientendaten verwendet wird, um für Gesundheitsinformatik-Projekte innerhalb der Datenschutzbestimmungen realistische Szenarien zu simulieren. Der Datensatz _"Breast Cancer"_ wurde ausgewertet.
Eine ausführliche Beschreibung des Datensatzes: [Quelldaten](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Quelldaten)

**Übersicht der Datenformate:**
Datenart | Details | Format(e)
-- | -- | --
Quelldaten | von Synthea bereitgestellte Tabellen mit Rohdaten | .csv
Primärdaten, Sekundärdaten | SQLite Datenbank, extrahierte Analysetabellen | .db, .csv
Code | Colab Notebooks, SQL Statements | .ipynb, .sql
Dokumentation | Metadaten, Diagramme | .md, .png
Ergebnisse | Tabellen, Abbildungen | .csv, .png

### B. Datenverarbeitung und Analyse

**Die Datenverarbeitung innerhalb des Projekts umfasst die folgenden Schritte:**
- Erstellung Quelldatenbank: 
   -  Import der [Quelldaten](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Quelldaten) im csv-Format in eine [SQLite-Datenbank](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/teamb_import_csv_into_sql.ipynb)
- Strukturiertes festlegen des [ETL Prozess](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/ETL%E2%80%90Prozess): 
  -  Das Data Warehouse wurde mittels SQL Commands erstellt und in ein [Pyton-skript](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/Datawarehouse_TeamB_V2_20240204.ipynb) eingearbeitet. 
  -  Verschiedene Schritte der [Pseudonymisierung (Kapitel DSFA)](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung#anonymisierung--pseudonymisierung) und [Anonymierung](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Anonymisierung)

**Analyse der Daten:**
- [Explorative Datenanalyse (EDA)](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/EDA_template_teamb.ipynb) zur Analyse der Datenqualität 
- [Statistischer Analyse Plan](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Statistischer-Analyse-Plan) 
- Beantwortung der Forschungsfrage -> [Datenanalyse und Resultate](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Datenanalyse-und-Resultate)

### C. Massnahmen zur Qualitätssicherung

Das Data Warehaouse in diesem Projekt wurde mittles SQL-Commands erstellt, und anschliessend in ein Pyton Skript eingearbeitet.
Im Rahme der Erstellung des Data Warehouse mittles SQL wurden folgende mögliche Qualitätsmengel behoben:
- Duplikate (mehrfach vorliegende Datensätze)
- Vollständigkeit der Daten (leere Datensätze, fehlende Werte)

Im Anschluss wurde der Datensatz mittles [explorativer Datenanalyse (EDA)](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/EDA_template_teamb.ipynb) auf Plausibilität überprüft.

## 2. Datenspeicherung und Datenzugriff
### A. Dateiorganisation
Die Organisation der Dateien innerhalb des öffentlichen [GitHub Repository](https://github.com/Fuenfgeld/DMA2024TeamB):
- _**Code**_ für die generierten und verwendeten Skripte
- _**Daten**_ für die bereitgestellten und erzeugten Datensätze
- _**Dokumentation**_ für die projektbezogene Dokumentation der Daten und Datenverarbeitung

### B. Datenzugriff:
Öffentliches GitHub Repository
- Leserechte: Öffentlichkeit
- Schreibrechte: alle Projektbeteiligte
- Adminrechte: Projektleitung

## 3. Datendokumentation und Metadaten erstellen
Die Dokumentation der Daten und Datenverarbeitung erfolgt im öffentlichen [Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) des GitHub Repositories.
Angaben zur [Systemumgebung](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Systemumgebung) sind im Wiki hinterlegt.

## 4. Data Sharing

### A. Erfüllung der FAIR-Prinzipien

**_Findable_ (Auffindbarkeit):**
Es erfolgt eine umfangreiche Dokumentation der im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) mit direkten Links zu den entsprechenden Codes oder Daten.

**_Accessible_ (Zugänglichkeit):**
Über das [GitHub Repository](https://github.com/Fuenfgeld/DMA2024TeamB/) besteht ein öffentlicher Zugriff auf die im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) sowie die im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) verfügbare Dokumentation und Metadaten.
Für den Zugriff auf die öffentlich bereitgestellten Daten ist keine weitere Authentifizierung oder Autorisierung notwendig.

**_Interoperable_ (Interoperabilität):**
Im Projekt werden plattformunabhängige Standard-Dateiformate verwendet (vgl. [Beschreibung der Forschungsdaten](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Datenmanagementplan/_edit#a-beschreibung-der-forschungsdaten)).

**_Reusable_ (Wiederverwendbarkeit):**
Es erfolgt eine umfangreiche Dokumentation der im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) mit direkten Links auf den entsprechenden Code oder die Daten.

### B. Archivierung

Die Archivierung der in diesem Projekt verarbeiteten und erstellten Daten, Codes, Skripte und Ergebnisse erfolgt über das bereitgestellte GitHub Repository [Fuenfgeld/DMA2024TeamB](https://github.com/Fuenfgeld/DMA2024TeamB). Vgl. -> [Archivierungskonzept](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Archivierungskonzept)