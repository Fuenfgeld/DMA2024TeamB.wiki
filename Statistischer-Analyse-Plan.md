# ## ### # Statistische Analyse

Es werden deskriptive Statistiken angewendet, um einen ersten Überblick über die Daten zu erhalten. Es werden Mittelwerte, Standardabweichungen, Median und Interquartilsabstände für verschiedene Variablen berechnet, um zentrale Tendenzen und Streuungen zu verstehen.

Die statistische Analyse wird sich auf T-Tests konzentrieren, um Gruppen zu vergleichen. Eine spezielle Beachtung wird der Prüfung auf Normalverteilung und der Anpassung der Analyse an nicht-parametrische Verfahren gelten. Dies dient dazu, eine adäquate und verlässliche Auswertung sicherzustellen.

Die Daten werden durch Diagramme, v.a. in Form von Boxplots visualisiert, um Unterschiede leichter erfassbar zu machen. Dies fördert eine anschauliche Interpretation der Ergebnisse und erleichtert die Kommunikation der Schlussfolgerungen.

Die statistische Analyse wird es ermöglichen, Forschungsfragen zu beantworten und formulierten Hypothesen zu prüfen. Die sorgfältige Anwendung statistischer Methoden wird eine fundierte Grundlage für die Ableitung von Erkenntnissen und die Formulierung von Empfehlungen schaffen.

# Tabellen

Die folgenden Tabellen dienen als Orientierung für die statistische Analyse und zur Definition notwendiger Variablen, die aus dem Quelldatensatz extrahiert und ggf. transformiert werden müssen.

### Tabelle 1. Patienten Charakteristika

| Patientenmerkmal          | Subkategorie       | N (%) / Mittelwert (STABW)                           |
|---------------------------|--------------------|-----------------------------------------|
| Alter bei Diagnose        | 20-29              |                     |
|                           | 30-39              |                                         |
|                           | 40-49              |                                         |
|                           | 50-59              |                                         |
|                           | 60-69              |                                         |
|                           | >=70               |                                         |
|                           | Mittelwert (STABW)  |                      |
|                           | Range (min, max)    |                                         |
|                           | Fehlend            |                                         |
| Alter beim Studieneinschluss | Mittelwert (STABW)  |                     |
|                           | Range (min, max)    |                                         |
|                           | Fehlend            |                                         |
| Ethnizität                | Nicht-Hispanisch    |                                         |
|                           | Hispanisch          |                                         |
| Geschlecht                | Weiblich            |                                         |
|                           | Männlich            |                                         |
| Marital Status            | Verheiratet         |                                         |
|                           | Ledig              |                                         |
|                           | Unbekannt          |                                         |
| Anzahl Komorbiditäten     | 0                  |                                         |
|                           | 1                  |                                         |
|                           | 2                  |                                         |
|                           | 3 oder mehr         |                                         |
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
| Sonstige Medikation       | Ja                 |                                         |
|                           | Nein               |                                         |



### Tabelle 2. Patientencharakteristika nach dem Komorbiditäts-Status

| Patientenmerkmal          | Subkategorie       | Subgruppe mit Komorbidität (N (%) / MW +/- STABW) | Subgruppe ohne Komorbidität (N (%) / MW +/- STABW) |
|---------------------------|--------------------|-----------------------------|-----------------------------|
| Alter bei Diagnose        | 20-29              |                             |                             |
|                           | 30-39              |                             |                             |
|                           | 40-49              |                             |                             |
|                           | 50-59              |                             |                             |
|                           | 60-69              |                             |                             |
|                           | >=70               |                             |                             |
|                           | Mittelwert (STABW)  |                             |                             |
|                           | Range (min, max)    |                             |                             |
|                           | Fehlend            |                             |                             |
| Alter beim Studieneinschluss | Mittelwert (STABW)  |                             |                             |
|                           | Range (min, max)    |                             |                             |
|                           | Fehlend            |                             |                             |
| Ethnizität                | Nicht-Hispanisch    |                             |                             |
|                           | Hispanisch          |                             |                             |
| Geschlecht                | Weiblich            |                             |                             |
|                           | Männlich            |                             |                             |
| Marital Status            | Verheiratet         |                             |                             |
|                           | Ledig              |                             |                             |
| Anzahl Komorbiditäten     | 0                  |                             |                             |
|                           | 1                  |                             |                             |
|                           | 2                  |                             |                             |
|                           | 3 oder mehr         |                             |                             |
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
| Sonstige Medikation       | Ja                 |                             |                             |
|                           | Nein               |                             |                             |

### Tabelle 3: Primäres Studienziel - Einfluss von Komorbiditäten auf QoL

| Vergleichsgruppen                  | mit Komorbidität| ohne Komorbidität| p-Wert |
|------------------------------------|--------------------------------------------|----------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 4: Altersbedingte QoL-Analyse

| Vergleichsgruppen                      | Alter < 70 | Alter >=70| p-Wert  |
|----------------------------------------|-----------------------------|-------------------------------|-----------------------------------------|
|                    | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 5: Ethnisch-bedingte QoL-Analyse

| Vergleichsgruppen                            | hispanisch | nicht-hispanisch | p-Wert|
|----------------------------------------------|--------------------------------------|--------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL, hispanisch) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 6: Geschlechtsspezifische QoL-Analyse

| Vergleichsgruppen                            | Weiblich | Männlich | p-Wert |
|----------------------------------------------|-----------------------------------|------------------------------------|-----------------------------------------|
|              | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 7: Einfluss von Chemotherapie auf QoL

| Vergleichsgruppen                       | mit Chemo | ohne Chemo| p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 8: Einfluss von zielgerichteten Therapie auf QoL

| Vergleichsgruppen                       | mit zielger. Therapie | ohne zielger. Therapie | p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |
 
### Tabelle 9: Einfluss nicht-Krebs-bedingter Medikamente auf QoL

| Vergleichsgruppen                                       | mit Med | ohne Med| p-Wert|
|--------------------------------------------------------|-----------------------------------|-------------------------------------|-----------------------------------------|
|           | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 10: Komorbiditäten

| Komorbiditäten     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Coronary Heart Disease                       |     0   |     
|    Atrial Fibrillation                       |     3 (27.3)  |     
|    Cardiac Arrest                       |     0   |     
|    History of cardiac arrest (situation)                       |     0   |     
|    Stroke                       |     2 (18.2)  |     
|    Myocardial Infarction                       |     0   |   
|    History of myocardial infarction (situation)  |    0    |    

### Tabelle 11: Chemotherapien

| Chemotherapien     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Epirubicin Hydrochloride                       |   2 (18.2)      |     
|    Cyclophosphamide                       |   1 (9.1)      |     
|    Paclitaxel                       |   2 (18.2)     |     


### Tabelle 12: Zielgerichtete Tumortherapien

| Therapie     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Anastrozole (AI)                       |   2 (18.2)     |     
|    Trastuzumab (anti-HER2 antibody)                      |   1 (9.1)     |     
|    Palbociclib (CDK4/6 inhibitor)                       |   1 (9.1)     |   
|    Tamoxifen (SERM)                       |  3 (27.3)      |  
|    Abemaciclib (CDK4/6 inhibitor) / Verzenio                       |   1 (9.1)     |  


### Tabelle 13: Sonstige Medikation

| Sonstige Medikation         | N (%) |
|-----------------------------|-------|
| Clopidogrel                 |    0 (0)   |
| Simvastatin                 |    0 (0)   |
| Amlodipine                  |    0 (0)   |
| Nitroglycerin               |    0 (0)   |
| Warfarin Sodium             |    0 (0)   |
| Verapamil Hydrochloride     |    0 (0)   |
| Digoxin                     |    0 (0)   |
| Epinephrine                 |    0 (0)   |
| Amiodarone hydrocholoride   |    0 (0)   |
| Alteplase                   |    0 (0)   |
| Atropine Sulfate            |    0 (0)   |
| Atorvastatin                |    0 (0)   |
| Captopril                   |    0 (0)   |


# Abbildungen