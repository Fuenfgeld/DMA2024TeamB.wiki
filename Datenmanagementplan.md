## 1. Administrative Daten

|          | Übersicht |
| ---      | ---       |
| Projektname  | DMA2024TeamB | 
| Projekttitel | _PRECISE-BC: Probing QALY Changes in Breast Cancer with and without Comorbidities_ |
| Projektbeschreibung | Retrospektive Studie, die sich der umfassenden Analyse der Auswirkungen von Brustkrebs widmet, unter Nutzung eines synthetisch hergestellten Datensatz. [Projekoutlines](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Projektoutline-und-Studienziele)|
| Projektlaufzeit | 15.01.2024 / .. |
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

## 3. Datenmanagement
### 3.1 Datenerhebung

**A. Beschreibung der Forschungsdaten**

Die Datengrundlage des Projekts ist einer von [Synthea](https://github.com/synthetichealth/synthea) generierter Datensatz aus synthetischen Patientendaten. Synthea ist eine Open-Source-Softwareplattform, die für die Generierung von synthetischen Patientendaten verwendet wird, um für Gesundheitsinformatik-Projekte innerhalb der Datenschutzbestimmungen realistische Szenarien zu simulieren. Der Datensatz _"Breast Cancer"_ wurde ausgewertet.

**B. Datenverarbeitung und Analyse**

Die Datenverarbeitung innerhalb des Projekts umfasst die folgenden Schritte:
- Erstellung Quelldatenbank: Import der Quelldaten in eine SQLite-Datenbank 
- ETL Prozess: Extraktion und Transformation der Daten und Import in ein Data Warehouse 
- Anonymisierung und Pseudonymisierung
- Analyse der Daten 

**C. Massnahmen zur Qualitätssicherung**

Die Qualität der Daten wird überprüft auf:
- Duplikate (mehrfach vorliegende Datensätze)
- Vollständigkeit der Daten (leere Datensätze, fehlende Werte)
- Plausibilität



### 3.2 Datenspeicherung und Datenzugriff
### 3.3 Datendokumentation und Metadaten erstellen
### 3.4 Data Sharing
Die Archivierung der in diesem Projekt verarbeiteten und erstellten Daten, Codes, Skripte und Ergebnisse erfolgt über das bereitgestellte GitHub Repository [Fuenfgeld/DMA2024TeamB](https://github.com/Fuenfgeld/DMA2024TeamB).
