### PRECISE_BC  _UNDER CONSTRUCTION_

## Kurzbeschreibung des Projektes


Obwohl synthetische Daten selbst keine personenbezogenen Informationen enthalten, können sie dennoch sensible Informationen oder Muster enthalten, die Rückschlüsse auf reale Personen ermöglichen könnten, insbesondere wenn sie in Verbindung mit anderen Datenquellen verwendet werden (hier nicht der Fall). Daher ist es wichtig, potenzielle Datenschutzrisiken zu identifizieren und angemessene Schutzmassnahmen zu ergreifen.

     


## Massnahmen zur Risikominderung
###  1. Analyse der Datenerzeugungsmethoden:

Auf Grund der Verwendung von synthetischen Daten muss eine Analyse der Datenerzeugungsmethoder erfolgen.
Die Grundlage von Synthea™ basiert auf mehreren Prinzipien und Techniken:

**Generative Modellierung**: Synthea™ verwendet generative Modelle und Algorithmen, um realistische Patientendaten zu erstellen, die auf statistischen Annahmen, medizinischem Wissen und den Eigenschaften echter Gesundheitsdaten basieren. Dabei werden verschiedene Faktoren wie demografische Merkmale, medizinische Vorgeschichte, Krankheitsverläufe und Behandlungen berücksichtigt.

**Anonymisierung**: Synthea™ stellt sicher, dass die generierten Patientendaten keine direkten Verbindungen zu realen Personen aufweisen und somit die Privatsphäre und den Datenschutz gewährleisten. Persönlich identifizierbare Informationen werden anonymisiert oder pseudonymisiert, um die Rückverfolgbarkeit zu verhindern.

### 2. Anonymisierung / Pseudonymisierung

Da es sich in unserem Projekt um synthetische Daten handelt, werden die Quelldaten (.csv Files) trotz der enthaltenen personenbezogenen Daten nicht anonymisiert oder pseudonymisiert und unverändert im GitHub Repository bereitgestellt. Im realen Leben würden diese Informationen beispielsweise in einem Patienteninformationssystem gespeichert, das über eine Regulierung verfügt und das durch diverse Sicherheitsmassnahmen gegen unbefugten Zugriff schützt ist. 

Zwecks Übung wurden folgende Überlegungen zur Anonymisierung und Aggregation sensibler Informationen im ETL-Prozess druchgeführt: 
- Im Sinne der Datenminimierung werden nur die für die Beantwortung der Forschungsfrage relevanten personenbezogenen Informationen aus der Quelldatendatenbank in die Data Warehouse-Datenbank überfürht.
- Pseudoanonymisierung: Ersetzten der Synthea™ Patienten-ID durch eine zufällige, vortlaufenden Studien-ID. (LINK COLAB-BOOK)
- Agreggation von Informationen: Ersetzen des Geburtsdatums durch Alterskategorien, z.B. 40-45 Jahre, 45-50 Jahre usw.




Mögliches Risiko
Datenverlust:
Datenmissbrauch:
