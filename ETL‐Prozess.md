# Einleitung

Der ETL-Prozess, welcher die Phasen der Extraktion, Transformation und Laden umfasst, stellt einen essenziellen Schritt in der Datenintegrationsmethodik dar. Er ermöglicht die effiziente Übertragung von Daten aus heterogenen Quellen in ein zentrales System, wo sie harmonisiert und für weiterführende Analysen vorbereitet werden.

**Extraktion (Extraction):**

In dieser Phase werden Daten aus diversen heterogenen Datenquellen selektiert und extrahiert, um eine konsolidierte Informationsbasis zu schaffen. Diese Vorgehensweise gewährleistet die Erfassung relevanter Daten für weiterführende Analytik oder Speicherungszwecke.

**Transformation (Transformation):**

Durch gezielte Transformationen werden die extrahierten Daten in eine einheitliche Struktur überführt, um Kohärenz und Konsistenz zu gewährleisten. Diese Stufe zielt darauf ab, Inkonsistenzen zu beseitigen und die Daten für spezifische Anwendungsfälle vorzubereiten, wodurch ihre analytische Aussagekraft erhöht wird.

**Laden (Loading):**

Die transformierten Daten werden in ein definiertes Zielsystem integriert, wobei sie in einer organisierten Struktur für weitere Analysen und Reportingzwecke bereitgestellt werden. Das Laden der Daten in ein dediziertes System ermöglicht eine zentrale Datenspeicherung, um eine kohärente Datenbasis für umfassende Analysen sicherzustellen.

# ETL-Star-Schema
Ein _Star_-Schema ist eine Datenmodellierungstechnik, die häufig in Data Warehouses für die Organisation von Daten verwendet wird. Es besteht aus einer zentralen Fact-Tabelle, die mit mehreren Dimensionstabellen verbunden ist. Dieses Modell bildet einen "Stern" mit der Fact-Tabelle als Mittelpunkt und den Dimensionstabellen als Strahlen. _Star_-Schemata sind flexibel und leicht erweiterbar. Neue Dimensionen können problemlos hinzugefügt werden, ohne die bestehende Struktur zu beeinträchtigen. Das ist wichtig, wenn zusätzliche Aspekte in zukünftigen Analysen berücksichtigt werden sollen.
Die Sternstruktur ist intuitiv und leicht verständlich. Es ermöglicht klare Beziehungen zwischen den Fakten und den beschreibenden Dimensionen, was die Analyse und Berichterstellung vereinfacht.
Abfragen können effizient durchgeführt werden, da die Daten in einer klaren, denormalisierten Struktur vorliegen. Dies führt zu schnelleren Analyseergebnissen, insbesondere wenn komplexe Abfragen über verschiedene Dimensionen hinweg erforderlich sind.
Durch die Verwendung von Indizes und aggregierten Werten in der Fact-Tabelle kann die Abfrageleistung verbessert werden. Dies ist besonders wichtig, wenn große Datenmengen analysiert werden.

Bestandteile eines ETL-Star-Schemas:

**Fact-Tabelle:**

Enthält die Fakten oder numerischen Messungen, die analysiert werden sollen (z.B., QoL-Werte nach Brustkrebsdiagnose) und verwendet Fremdschlüssel, um mit den Dimensionstabellen verbunden zu werden.

**Dimensionstabellen:**

Jede Dimensionstabelle repräsentiert eine beschreibende Dimension (z.B., Patienteninformationen, Diagnosedaten, Alter, Ethnizität, Geschlecht, Behandlungen, Medikationen) und enthält Attribute und Hierarchien, um die Dimension zu charakterisieren. Eine Dimensionstabelle verwendet Primärschlüssel, die in der Fact-Tabelle als Fremdschlüssel referenziert werden.


**Begründung für die Wahl des Schemas:**

In unserem Fall, bei der Analyse von QoL-Werten verschiedener Subgruppen, bietet das _Star_-Schema eine geeignete Struktur, um relevante Dimensionen (wie Patientenmerkmale, Diagnosedetails und Behandlungsdaten) mit den Hauptfakten zu verbinden. Diese Struktur erleichtert die Analyse verschiedener Einflussfaktoren auf die QoL-Werte und ermöglicht eine fundierte Erkenntnisgewinnung.

## ETL-Schema von PRECISE-BC

Um die Studienziele zu erreichen, sollen die folgenden Fact- und Dimensionstabellen verwendet werden:


```mermaid
flowchart TB
    B(d_Patient) --- A[F_BreastCancerQoL]
    C(d_Agegroups) --- A
    D(d_Comorbidity) --- A
    A --- E(d_Cancertherapy)
    A ---F(d_Medication)
    A ---G(d_Primarytumor)
```

**Primäres Studienziel - Analyse des Einflusses von Komorbiditäten auf den QoL-Wert nach Brustkrebsdiagnose:**
- *Fact-Tabelle:* `F_BreastCancerQoL`
- *Dimensionstabellen:*
  - `d_Patient` (enthält demografische Informationen)
  - `d_Comorbidity` (enthält Informationen zu Komorbiditäten)

**Sekundäre Studienziele:**
a. **Altersbedingte QoL-Analyse:**
   - *Fact-Tabelle:* `F_BreastCancerQoL`
   - *Dimensionstabellen:*
     - `d_Patient`
     - `d_AgeGroup` (separate Tabelle für Altersgruppen)

b. **Ethnisch-bedingte QoL Analyse:**
   - *Fact-Tabelle:* `F_BreastCancerQoL`
   - *Dimensionstabellen:*
     - `d_Patient` (Enthält Ethnizität)

c. **Geschlechtsspezifische QoL-Analyse:**
   - *Fact-Tabelle:* `F_BreastCancerQoL`
   - *Dimensionstabellen:*
     - `d_Patient` (Enthält Geschlecht)

d. **Einfluss von Chemotherapie auf QoL:**
   - *Fact-Tabelle:* `F_BreastCancerQoL`
   - *Dimensionstabellen:*
     - `d_Patient`
     - `d_Cancertherapy` (enthält Informationen zur Krebstherapie)

e. **Einfluss nicht-Krebs-bedingter Begleitmedikationen auf QoL:**
   - *Fact-Tabelle:* `F_BreastCancerQoL`
   - *Dimensionstabellen:*
     - `d_Patient`
     - `d_Medication` (enthält Informationen zu nicht-Krebs-bedingten Begleitmedikationen)


## Star Schema des Data Warehouses


![DataWarehouse_Schema_V10_20240204](https://github.com/Fuenfgeld/DMA2024TeamB/assets/156616648/eee346be-2341-474c-b61e-cb5c71ade923)


# Transformation in Mapping


*Fact-Tabelle:* `F_BreastCancerQoL`

| Data Warehouse Variable | Ursprungsquellvariable | Bedeutung             |
|-------------------------|------------------------|-----------------------|
| Agre_group_diagnosis    | N/A                 | Kategorien des Alters zum Zeitpunkt der Diagnose: 1; 2; 3; 4; 0  aus d_Agegroups |
| Primary_Tumor_ID          | N/A    | ID aus d_Primarytumor  |
| Comorbidity_ID          | N/A    | ID aus d_Comorbidity  |
| Commorbidity_Yes_No     | conditions.description | IF conditions.description IS NOT NULL AND conditions.code IS NOT 254837009 THAN Commorbidity_YESNO IS YES; IF conditions.code ≠ 254837009 AND conditions.description IS NULL THAN Commorbidity_YESNO IS NO |
| Ethnicity                    | Patients.Ethnicity                   | ...                   |
| Gender                     | Patients.Gender                  | ...                   |
| Cancertherapy_ID                     | N/A                    | ID aus d_Cancertherapy                  |
| Chemotherapy YesNo                     |                     | IF Medications.Reasoncode IS 254837009 AND Medication.CODE IS  1732186   OR 1734919    OR 583214 THAN Chemotherapy_Yes_NO IS "YES", Otherwise "NO"    |
| Targetedtherapy YesNO                  |                     | IF Medications.Reasoncode IS 254837009 AND Medication.CODE IS  199224   OR 2119714    OR 1601380 OR  198240 OR 1946840 THAN Targetedtherapy_Yes_NO IS "YES", Otherwise "NO"                   |
| Medication_ID                     | N/A                   | ID aus d_Medciations                   |
| Medication_YesNo                   |                 | IF Medications.Reasoncode IS NOT NOT 254837009 AND Medication.CODE IS NOT NULL THAN Medication_YesNo IS "YES", Otherwise "NO"                      |
| QoL_Value_First                   | Observations.Value                    | USE Observation.value IF Observations.CODE IS "QOLS" AND  Observations.Date IS MINIMUM                 |
| QoL_Value_LAST                  | Observations.Value                    | USE Observation.value IF Observations.CODE IS "QOLS" AND  Observations.Date IS MAXIMUM                 |


*D-Tabelle:* d_Primarytumor
| Data Warehouse Variable | Ursprungsquellvariable | Bedeutung             |
|-------------------------|------------------------|-----------------------|
|ID|   Encounter aus Observations  |   |
|HER2_Status| VALUE aus Observations WHEN Code IS "85319-2"    |   |-
|HR_Status|  VALUE aus Observations WHEN Code IS "10480-2"   |   |
|Stage| VALUE aus Observations WHEN Code IS "21908-9"    |   |
|Nodal_Status|  VALUE aus Observations WHEN Code IS "21906-3"   |   |
|T_Status|  VALUE aus Observations WHEN Code IS "21905-5"   |   |
|M_Status|  VALUE aus Observations WHEN Code IS "21907-1"   |   |
