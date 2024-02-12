# Statistische Analyse

Es werden deskriptive Statistiken angewendet, um einen ersten Überblick über die Daten zu erhalten. Es werden Mittelwerte, Standardabweichungen, Median und Interquartilsabstände für verschiedene Variablen berechnet, um zentrale Tendenzen und Streuungen zu verstehen.

Die statistische Analyse wird sich auf T-Tests konzentrieren, um Gruppen zu vergleichen. Eine spezielle Beachtung wird der Prüfung auf Normalverteilung und der Anpassung der Analyse an nicht-parametrische Verfahren gelten. Dies dient dazu, eine adäquate und verlässliche Auswertung sicherzustellen.

Die Daten werden durch Diagramme, v.a. in Form von Boxplots visualisiert, um Unterschiede leichter erfassbar zu machen. Dies fördert eine anschauliche Interpretation der Ergebnisse und erleichtert die Kommunikation der Schlussfolgerungen.

Die statistische Analyse wird es ermöglichen, Forschungsfragen zu beantworten und formulierten Hypothesen zu prüfen. Die sorgfältige Anwendung statistischer Methoden wird eine fundierte Grundlage für die Ableitung von Erkenntnissen und die Formulierung von Empfehlungen schaffen.

# Tabellen

Die folgenden Tabellen dienen als Orientierung für die statistische Analyse und zur Definition notwendiger Variablen, die aus dem Quelldatensatz extrahiert und ggf. transformiert werden müssen.

### Tabelle 1. Patienten Charakteristika

| Patientenmerkmal          | Subkategorie       | N (%)                            |
|---------------------------|--------------------|-----------------------------------------|
| Alter bei Diagnose        | <50             |        6 (54.5)                                 |
|                           | >=50               |      5 (45.5)                                   |
| Ethnizität                | Nicht-Hispanisch    |      9 (81.8)                                   |
|                           | Hispanisch          |       2 (18.2)                                  |
| Geschlecht                | Weiblich            |        10 (90.9)                                 |
|                           | Männlich            |        1 (9.1)                                 |
| Marital Status            | Verheiratet         |       9 (81.8)                                  |
|                           | Ledig              |        2 (18.2)                                |
| Anzahl Komorbiditäten     | 0                  |        8 (72.7)                                |
|                           | 1                  |        1 (9.1)                                |
|                           | 2                  |        2 (18.2)                                |
|                           | 3 oder mehr         |       0 (0)                                 |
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
| Sonstige Medikation       | Ja                 |              0 (0)                           |
|                           | Nein               |            11 (100)                             |



### Tabelle 2. Patientencharakteristika nach dem Komorbiditäts-Status

| Patientenmerkmal          | Subkategorie       | Subgruppe ohne Komorbidität (N (%)) | Subgruppe mit Komorbidität (N (%)) |
|---------------------------|--------------------|-----------------------------|-----------------------------|
| Alter bei Diagnose        | <50                |             6 (54.5)               |          0 (0)                   |
|                           | >=50               |             2 (18.2)                |           3 (27.3)                 |
| Ethnizität                | Nicht-Hispanisch    |             8 (72.7)               |                1 (9.1)             |
|                           | Hispanisch          |             0                |               2 (18.2)              |
| Geschlecht                | Weiblich            |           7 (63.6)                  |                 3 (27.3)           |
|                           | Männlich            |           1 (9.1)                 |        0 (0)                     |
| Marital Status            | Verheiratet         |            6 (54.5)                |               3 (27.3)             |
|                           | Ledig              |            2 (18.2)                 |            0 (0)                 |
| Anzahl Komorbiditäten     | 0                  |           8 (72.7)                  |         0 (0)                   |
|                           | 1                  |              0 (0)                |           1 (9.1)                |
|                           | 2                  |             0 (0)                 |           2 (18.2)                 |
|                           | 3 oder mehr         |            0 (0)                  |          0 (0)                  |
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
| Sonstige Medikation       | Ja                 |        0 (0)                    |                 0 (0)            |
|                           | Nein               |       11 (100)                      |          11 (100)                   |

### Tabelle 3: Primäres Studienziel - Einfluss von Komorbiditäten auf QoL

| Vergleichsgruppen                  | mit Komorbidität| ohne Komorbidität| p-Wert |
|------------------------------------|--------------------------------------------|----------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) | 0.87 (0.09) | 0.93 (0.09) | p= 0.228|
| QoL (letzter dokumentierter) | 0.77 (0.09) | 0.84 (0.06) | p= 0.111|
| QoL (Diff) | -0.1 (0.16) | -0.09 (0.11) | p= 0.899|

### Tabelle 4: Altersbedingte QoL-Analyse

| Vergleichsgruppen                      | Alter >=50 | Alter <50| p-Wert  |
|----------------------------------------|-----------------------------|-------------------------------|-----------------------------------------|
|                    | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) | 0.89 (0.09) | 0.92 (0.09) | p=0.478 |
| QoL (letzter dokumentierter) | 0.81 (0.12) | 0.81 (0.03)  | p=0.975 |
| QoL (Diff) | -0.08 (0.16) | -0.11 (0.10)  | p= 0.597 |


### Tabelle 5: Ethnisch-bedingte QoL-Analyse

| Vergleichsgruppen                            | hispanisch | nicht-hispanisch | p-Wert|
|----------------------------------------------|--------------------------------------|--------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL, hispanisch) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) | 0.90 (0.10) | 0.91 (0.09) |p= 0.894 |
| QoL (letzter dokumentierter) | 0.80 (0.10) |  0.82 (0.08)| p= 0.765|
| QoL (Diff) | -0.10 (0.20) | -0.09 (0.10) | p= 0.924 |


### Tabelle 6: Geschlechtsspezifische QoL-Analyse

| Vergleichsgruppen                            | Weiblich | Männlich | p-Wert |
|----------------------------------------------|-----------------------------------|------------------------------------|-----------------------------------------|
|              | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) | 0.90 (0.09) | 1.00 (0.00) | p= 0.331 |
| QoL (letzter dokumentierter) | 0.81 (0.08) | 0.90 (0.00)  | p= 0.304 |
| QoL (Diff) | -0.09 (0.13) | -0.10 (0.00)  | p= 0.966|

### Tabelle 7: Einfluss des Beziehungsstatus auf QoL

| Vergleichsgruppen                                       | verheiratet | single| p-Wert|
|--------------------------------------------------------|-----------------------------------|-------------------------------------|-----------------------------------------|
|           | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) | 0.91 (0.10) | 0.85 (0.05)  | p= 0.401 |
| QoL (letzter dokumentierter) | 0.80 (0.07) | 0.90 (0.10)  | p= 0.125 |
| QoL (Diff) | -0.11 (0.13) | 0.05 (0.05)  | p= 0.108 |


### Tabelle 8: Einfluss von Chemotherapie auf QoL

| Vergleichsgruppen                       | mit Chemo | ohne Chemo| p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
| QoL (Diff) |  |  | |

### Tabelle 9: Einfluss von zielgerichteten Therapie auf QoL

| Vergleichsgruppen                       | mit zielger. Therapie | ohne zielger. Therapie | p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |T-Tests/Mann-Whitney U-Tests |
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
|    Paclitaxel                       |   3 (27.3)     |     


### Tabelle 12: Zielgerichtete Tumortherapien

| Therapie     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Anastrozole (AI)                       |   1 (9.1)     |     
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