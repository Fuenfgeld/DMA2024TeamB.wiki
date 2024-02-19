# Statistische Analyse

Es werden deskriptive Statistiken angewendet, um einen ersten Überblick über die Daten zu erhalten. Es werden Mittelwerte, Standardabweichungen, Median und Interquartilsabstände für verschiedene Variablen berechnet, um zentrale Tendenzen und Streuungen zu verstehen.

Die statistische Analyse wird sich auf T-Tests konzentrieren, um Gruppen zu vergleichen. Eine spezielle Beachtung wird der Prüfung auf Normalverteilung und der Anpassung der Analyse an nicht-parametrische Verfahren gelten. Dies dient dazu, eine adäquate und verlässliche Auswertung sicherzustellen.

Die Daten werden durch Diagramme, v.a. in Form von Boxplots visualisiert, um Unterschiede leichter erfassbar zu machen. Dies fördert eine anschauliche Interpretation der Ergebnisse und erleichtert die Kommunikation der Schlussfolgerungen.

Die statistische Analyse wird es ermöglichen, Forschungsfragen zu beantworten und formulierten Hypothesen zu prüfen. Die sorgfältige Anwendung statistischer Methoden wird eine fundierte Grundlage für die Ableitung von Erkenntnissen und die Formulierung von Empfehlungen schaffen.

Alle Analysen orientieren sich an den Studienzielen und den vorab definierten Subgruppen.
Diese Informationen können unter dem Kapitel [Projektoutline und Studienziele](https://github.com/Fuenfgeld/DMA2024TeamB/wiki/Projektoutline-und-Studienziele) eingesehen werden.


# Tabellen

Die folgenden Tabellen dienen als Orientierung für die statistische Analyse und zur Definition notwendiger Variablen, die aus dem Quelldatensatz extrahiert und ggf. transformiert werden müssen.


### Tabelle 1. Patienten Charakteristika
Die Tabelle gibt einen Überblick über verschiedene Patientenmerkmale und deren Verteilung in den definierten Subkategorien.

| Patientenmerkmal          | Subkategorie       | N (%)                            |
|---------------------------|--------------------|-----------------------------------------|
| Alter bei Diagnose        | <50             |                                               |
|                           | >=50               |                                                |
| Ethnizität                | Nicht-Hispanisch    |                                              |
|                           | Hispanisch          |                                               |
| Geschlecht                | Weiblich            |                                                |
|                           | Männlich            |                                               |
| Marital Status            | Verheiratet         |                                                |
|                           | Ledig              |                                              |
| Anzahl Komorbiditäten     | 0                  |                                           |
|                           | 1                  |                                              |
|                           | 2                  |                                              |
|                           | 3 oder mehr         |                                             |
|HER2 positive              |       |                                         |
|HR positive                |       |                                         |
|Tumor Stage                |  1     |                                         |
|                           |  2     |                                         |
|                           |  3     |                                         |
|                           |  Fehlend     |                                         |
|Nodal Status               |  N0     |                                         |
|                           |  N1     |                                         |
|                           |  N2     |                                         |
|                           |  N3     |                                         |
|                           |  Fehlend     |                                         |
| Chemotherapie erhalten    | Ja                 |                                         |
|                           | Nein               |                                         |
| Andere Krebstherapie erhalten | Ja              |                                         |
|                           | Nein               |                                         |
| Sonstige Medikation       | Ja                 |                                               |
|                           | Nein               |                                                |



### Tabelle 2. Patientencharakteristika nach dem Komorbiditäts-Status
Diese Tabelle analysiert die Patientenmerkmale in Bezug auf den Komorbiditäts-Status und unterteilt die Daten in Subgruppen entsprechend des Vorhandenseins von Komorbiditäten.

| Patientenmerkmal          | Subkategorie       | Subgruppe ohne Komorbidität (N (%)) | Subgruppe mit Komorbidität (N (%)) |
|---------------------------|--------------------|-----------------------------|-----------------------------|
| Alter bei Diagnose        | <50                |                            |                                |
|                           | >=50               |                            |                                |
| Ethnizität                | Nicht-Hispanisch    |                            |                                |
|                           | Hispanisch         |                            |                                |
| Geschlecht                | Weiblich           |                            |                                |
|                           | Männlich           |                            |                                |
| Marital Status            | Verheiratet         |                            |                                |
|                           | Ledig              |                            |                                |
| Anzahl Komorbiditäten     | 0                  |                            |                                |
|                           | 1                 |                            |                                |
|                           | 2                  |                            |                                |
|                           | 3 oder mehr         |                            |                                |
|HER2 positive              |       |                                         |
|HR positive                |       |                                         |
|Tumor Stage                |  1     |                                         |
|                           |  2     |                                         |
|                           |  3     |                                         |
|                           |  Fehlend     |                                         |
|Nodal Status               |  N0     |                                         |
|                           |  N1     |                                         |
|                           |  N2     |                                         |
|                           |  N3     |                                         |
| Chemotherapie erhalten    | Ja                 |                             |                             |
|                           | Nein               |                             |                             |
| Andere Krebstherapie erhalten | Ja              |                             |                             |
|                           | Nein               |                             |                             |
| Sonstige Medikation       | Ja                 |                            |                                |
|                           | Nein               |                            |                                |

### Tabelle 3: Primäres Studienziel - Einfluss von Komorbiditäten auf QoL
Die Tabelle untersucht den Einfluss von Komorbiditäten auf die Lebensqualität (QoL) und verwendet Mann-Whitney U-Tests für den Vergleich.

| Vergleichsgruppen                  | mit Komorbidität| ohne Komorbidität| p-Wert |
|------------------------------------|--------------------------------------------|----------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |


### Tabelle 4: Altersbedingte QoL-Analyse
Hier wird die Lebensqualität in Bezug auf verschiedene Altersgruppen analysiert, wobei Mann-Whitney U-Tests verwendet werden.

| Vergleichsgruppen                      | Alter >=50 | Alter <50| p-Wert  |
|----------------------------------------|-----------------------------|-------------------------------|-----------------------------------------|
|                    | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter)|  |  | |
| QoL (Diff) |  |  | |


### Tabelle 5: Ethnisch-bedingte QoL-Analyse
Die Tabelle betrachtet die Lebensqualität in Bezug auf Ethnizität und verwendet Mann-Whitney U-Tests für den Vergleich.

| Vergleichsgruppen                            | hispanisch | nicht-hispanisch | p-Wert|
|----------------------------------------------|--------------------------------------|--------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL, hispanisch) ± STABW | Mittelwert (QoL) ± STABW | Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 6: Geschlechtsspezifische QoL-Analyse
In dieser Tabelle erfolgt die Analyse der Lebensqualität in Abhängigkeit des Geschlechts, wobei Mann-Whitney U-Tests angewendet werden.

| Vergleichsgruppen                            | Weiblich | Männlich | p-Wert |
|----------------------------------------------|-----------------------------------|------------------------------------|-----------------------------------------|
|              | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |



### Tabelle 7: Einfluss des Beziehungsstatus auf QoL
Die Tabelle untersucht den Einfluss des Beziehungsstatus auf die Lebensqualität mit Hilfe von Mann-Whitney U-Tests.

| Vergleichsgruppen                                       | verheiratet | single| p-Wert|
|--------------------------------------------------------|-----------------------------------|-------------------------------------|-----------------------------------------|
|           | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |


### Tabelle 8: Einfluss von Chemotherapie auf QoL
Hier wird analysiert, wie sich die Lebensqualität in Abhängigkeit von der Durchführung von Chemotherapie verändert, wobei Mann-Whitney U-Tests verwendet werden.

| Vergleichsgruppen                       | mit Chemo | ohne Chemo| p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |


### Tabelle 9: Einfluss von zielgerichteten Therapie auf QoL
Die Tabelle untersucht den Einfluss von zielgerichteten Therapien auf die Lebensqualität unter Verwendung von Mann-Whitney U-Tests.

| Vergleichsgruppen                       | mit zielger. Therapie | ohne zielger. Therapie | p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |
 
### Tabelle 10: Komorbiditäten
Diese Tabelle gibt einen Überblick über die Verteilung von verschiedenen Komorbiditäten in der Stichprobe.

| Komorbiditäten     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Coronary Heart Disease                       |        |     
|    Atrial Fibrillation                       |     |     
|    Cardiac Arrest                       |       |     
|    History of cardiac arrest (situation)                       |       |     
|    Stroke                       |       |     
|    Myocardial Infarction                       |        |   
|    History of myocardial infarction (situation)  |        |    



### Tabelle 11: Chemotherapien
Tabellen 11-13: Detailanalysen zu Chemotherapien, Zielgerichteten Tumortherapien, und Sonstiger Medikation
Diese Tabellen analysieren die Verteilung von spezifischen Therapien und Medikationen in der Stichprobe.


| Chemotherapien     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Epirubicin Hydrochloride                       |        |     
|    Cyclophosphamide                       |        |     
|    Paclitaxel                       |       |     


### Tabelle 12: Zielgerichtete Tumortherapien

| Therapie     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Anastrozole (AI)                       |       |     
|    Trastuzumab (anti-HER2 antibody)                      |       |     
|    Palbociclib (CDK4/6 inhibitor)                       |       |   
|    Tamoxifen (SERM)                       |       |  
|    Abemaciclib (CDK4/6 inhibitor) / Verzenio                       |       |  


### Tabelle 13: Sonstige Medikation

| Sonstige Medikation         | N (%) |
|-----------------------------|-------|
| Clopidogrel                 |       |
| Simvastatin                 |       |
| Amlodipine                  |       |
| Nitroglycerin               |       |
| Warfarin Sodium             |       |
| Verapamil Hydrochloride     |       |
| Digoxin                     |       |
| Epinephrine                 |       |
| Amiodarone hydrocholoride   |       |
| Alteplase                   |       |
| Atropine Sulfate            |       |
| Atorvastatin                |       |
| Captopril                   |       |


# Abbildungen

Die Ergebnisse sollen in Form von Boxplots visualisiert werden.