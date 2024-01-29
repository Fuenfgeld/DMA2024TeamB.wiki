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

Enthält die Fakten oder numerischen Messungen, die analysiert werden sollen (z.B., QALY-Werte nach Brustkrebsdiagnose und deren Veränderungen) und verwendet Fremdschlüssel, um mit den Dimensionstabellen verbunden zu werden.

**Dimensionstabellen:**

Jede Dimensionstabelle repräsentiert eine beschreibende Dimension (z.B., Patienteninformationen, Diagnosedaten, Alter, Ethnizität, Geschlecht, Behandlungen, Medikationen) und enthält Attribute und Hierarchien, um die Dimension zu charakterisieren. Eine Dimensionstabelle verwendet Primärschlüssel, die in der Fact-Tabelle als Fremdschlüssel referenziert werden.


**Begründung für die Wahl des Schemas:**

In unserem Fall, bei der Analyse von QALY-Werten nach Brustkrebsdiagnosen und deren Veränderungen unter und nach Therapie, bietet das _Star_-Schema eine geeignete Struktur, um relevante Dimensionen (wie Patientenmerkmale, Diagnosedetails und Behandlungsdaten) mit den Hauptfakten zu verbinden. Diese Struktur erleichtert die Analyse verschiedener Einflussfaktoren auf die QALY-Werte und ermöglicht eine fundierte Erkenntnisgewinnung.

## ETL-Schema von PRECISE-BC

Um die Studienziele zu erreichen, sollen die folgenden Fact- und Dimensionstabellen verwendet werden:


```mermaid
flowchart TB
    B(d_Patient) --- A[F_BreastCancerQALY]
    C(d_Diagnosis) --- A
    D(d_Comorbidity) --- A
    A --- E(d_Treatment)
    A ---F(d_Medication)
```

**Primäres Studienziel - Analyse des Einflusses von Komorbiditäten auf den QALY-Wert nach Brustkrebsdiagnose und dessen Veränderung:**
- *Fact-Tabelle:* `F_BreastCancerQALY`
- *Dimensionstabellen:*
  - `d_Patient` (enthält demografische Informationen)
  - `d_Diagnosis` (enthält Informationen zur Brustkrebsdiagnose)
  - `d_Comorbidity` (enthält Informationen zu Komorbiditäten)

**Sekundäre Studienziele:**
a. **Altersbedingte QALY-Analyse:**
   - *Fact-Tabelle:* `F_BreastCancerQALY`
   - *Dimensionstabellen:*
     - `d_Patient`
     - `d_Diagnosis`
     - `d_AgeGroup` (separate Tabelle für Altersgruppen)

b. **Ethnisch-bedingte QALY Analyse:**
   - *Fact-Tabelle:* `F_BreastCancerQALY`
   - *Dimensionstabellen:*
     - `d_Patient` (Enthält Ethnizität)
     - `d_Diagnosis`

c. **Geschlechtsspezifische QALY-Analyse:**
   - *Fact-Tabelle:* `F_BreastCancerQALY`
   - *Dimensionstabellen:*
     - `d_Patient` (Enthält Geschlecht)
     - `d_Diagnosis`

d. **Einfluss von Chemotherapie auf QALY:**
   - *Fact-Tabelle:* `F_BreastCancerQALY`
   - *Dimensionstabellen:*
     - `d_Patient`
     - `d_Diagnosis`
     - `d_Treatment` (enthält Informationen zur Chemotherapie)

e. **Einfluss nicht-Krebs-bedingter Begleitmedikationen auf QALY:**
   - *Fact-Tabelle:* `F_BreastCancerQALY`
   - *Dimensionstabellen:*
     - `d_Patient`
     - `d_Diagnosis`
     - `d_Medication` (enthält Informationen zu nicht-Krebs-bedingten Begleitmedikationen)

## Star Schema des Data Warehouses

![Shema Data Warehouse](https://ibb.co/PDJBYvp)


# Transformation in Mapping Tabellen

