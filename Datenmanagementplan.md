## 1. Administrative Daten

|          | Übersicht |
| ---      | ---       |
| Projektname  | DMA2024TeamB | 
| Projekttitel | _PRECISE-BC: Probing QALY Changes in Breast Cancer Patients with and without Comorbidities_ |
| Projektbeschreibung | Retrospektive Studie, die sich der umfassenden Analyse der Auswirkungen von Brustkrebs auf die QALY widmet, unter Nutzung eines synthetisch hergestellten Datensatz. -> [Projekoutlines](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Projektoutline-und-Studienziele)|
| Projektlaufzeit | 15.01.2024 / 15.02.2024 |
| Projektrahmen | Projektarbeit im Modul Datenmanagement und Archivierung im Umfeld der Forschung (BIDS-Masterstudiengang) |
| Finanzierung | Eigenfinanzierung | 
| Zuständige Ethikkommission | N/A | 

## 2. Verantwortlichkeit

| Rolle | Name |
| -- | -- |
| Projektleiter | Maximilian Fünfgeld | 
| Forscherin, Datenmanagerin | Martina Haberecker | 
| Forscherin, Datenmanagerin | Hanna Hübner |
| Forscherin, Datenmanagerin | Dorothea Lange |
| Forscher, Datenmanager | Moritz Milewski |


## 3. Datenmanagement
### 3.1 Datenerhebung

**A. Beschreibung der Forschungsdaten**

Die Datengrundlage des Projekts ist einer von [Synthea](https://github.com/synthetichealth/synthea) generierter Datensatz aus synthetischen Patientendaten. Synthea ist eine Open-Source-Softwareplattform, die für die Generierung von synthetischen Patientendaten verwendet wird, um für Gesundheitsinformatik-Projekte innerhalb der Datenschutzbestimmungen realistische Szenarien zu simulieren. Der Datensatz _"Breast Cancer"_ wurde ausgewertet.
Eine ausführliche Beschreibung des Datensatzes: [Quelldaten](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Quelldaten)

Übersicht:
Datenart | Details | Format(e)
-- | -- | --
Quelldaten | von Synthea bereitgestellte Tabellen mit Rohdaten | .csv
Primärdaten, Sekundärdaten | SQLite Datenbank, extrahierte Analysetabellen | .db, .csv
Code | Colab Notebooks, SQL Statements | .ipynb, .sql
Dokumentation | Metadaten, Diagramme | .md, .png
Ergebnisse | Tabellen, Abbildungen | .csv, .png

**B. Datenverarbeitung und Analyse**

Die Datenverarbeitung innerhalb des Projekts umfasst die folgenden Schritte:
- Erstellung Quelldatenbank: Import der [Quelldaten](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Quelldaten)
 im [csv-Format in eine SQLite-Datenbank](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/teamb_import_csv_into_sql.ipynb)
- Strukturiertes festlegen des [ETL Prozess](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/ETL%E2%80%90Prozess): Extraktion und Transformation der Daten und [Import in ein Data Warehouse](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/Datawarehouse_TeamB_V2_20240204.ipynb). 
- Anonymisierung und Pseudonymisierung

Analyse der Daten: 
- Explorative Datenanalyse (EDA) zur Analyse der [Datenqualität](https://github.com/Fuenfgeld/DMA2024TeamB/blob/main/Code/EDA_template_teamb.ipynb)

- [Statistischer Analyse Plan](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Statistischer-Analyse-Plan) Beantwortung der Forschungsfrage ([Ergebnisse](Link folg))

**C. Massnahmen zur Qualitätssicherung**

Die Qualität der Daten wird überprüft auf:
- Duplikate (mehrfach vorliegende Datensätze)
- Vollständigkeit der Daten (leere Datensätze, fehlende Werte)
- Plausibilität


### 3.2 Datenspeicherung und Datenzugriff
Dateiorganisation
Die Organisation der Dateien innerhalb des öffentlichen [GitHub Repository](https://github.com/Fuenfgeld/DMA2024TeamB):
- *Code* für die generierten und verwendeten Skripte
- *Daten* für die bereitgestellten und erzeugten Datensätze
- *Dokumentation* für die projektbezogene Dokumentation der Daten und Datenverarbeitung

Datenzugriff:
Öffentliches GitHub Repository
- Leserechte: Öffentlichkeit
- Schreibrechte: alle Projektbeteiligte
- Adminrechte: Projektleitung

### 3.3 Datendokumentation und Metadaten erstellen
Die Dokumentation der Daten und Datenverarbeitung erfolgt im öffentlichen [Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) des GitHub Repositories.

### 3.4 Data Sharing
Erfüllung der FAIR-Prinzipien:

**Findable (Auffindbarkeit):**
Es erfolgt eine umfangreiche Dokumentation der im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) mit direkten Links zu den entsprechenden Codes oder Daten.

**Accessible (Zugänglichkeit):**
Über das [GitHub Repository](https://github.com/Fuenfgeld/DMA2024TeamB/) besteht ein öffentlicher Zugriff auf die im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) sowie die im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) verfügbare Dokumentation und Metadaten.
Für den Zugriff auf die öffentlich bereitgestellten Daten ist keine weitere Authentifizierung oder Autorisierung notwendig.

**Interoperable (Interoperabilität):**
Im Projekt werden plattformunabhängige Standard-Dateiformate verwendet (vergleiche Beschreibug der Forschungsdaten weiter oben).

**Reusable (Wiederverwendbarkeit):**
Es erfolgt eine umfangreiche Dokumentation der im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2024TeamB/wiki) mit direkten Links auf den entsprechenden Code oder die Daten.

**Die Archivierung** der in diesem Projekt verarbeiteten und erstellten Daten, Codes, Skripte und Ergebnisse erfolgt über das bereitgestellte GitHub Repository [Fuenfgeld/DMA2024TeamB](https://github.com/Fuenfgeld/DMA2024TeamB).
