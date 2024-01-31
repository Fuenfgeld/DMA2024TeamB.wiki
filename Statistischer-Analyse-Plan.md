# Statistische Analyse

Es werden deskriptive Statistiken angewendet, um einen ersten Überblick über die Daten zu erhalten. Es werden Mittelwerte, Standardabweichungen, Median und Interquartilsabstände für verschiedene Variablen berechnet, um zentrale Tendenzen und Streuungen zu verstehen.

Die statistische Analyse wird sich auf T-Tests konzentrieren, um Gruppen zu vergleichen. Eine spezielle Beachtung wird der Prüfung auf Normalverteilung und der Anpassung der Analyse an nicht-parametrische Verfahren gelten. Dies dient dazu, eine adäquate und verlässliche Auswertung sicherzustellen.

Die Daten werden durch Diagramme, v.a. in Form von Boxplots visualisiert, um Unterschiede leichter erfassbar zu machen. Dies fördert eine anschauliche Interpretation der Ergebnisse und erleichtert die Kommunikation der Schlussfolgerungen.

Die statistische Analyse wird es ermöglichen, Forschungsfragen zu beantworten und formulierten Hypothesen zu prüfen. Die sorgfältige Anwendung statistischer Methoden wird eine fundierte Grundlage für die Ableitung von Erkenntnissen und die Formulierung von Empfehlungen schaffen.

# Tabellen

Die folgenden Tabellen dienen als Orientierung für die statistische Analyse und zur Definition notwendiger Variablen, die aus dem Quelldatensatz extrahiert und ggf. transformiert werden müssen.

### Tabelle 1. Patienten Charakteristika

| Patientenmerkmal          | Subkategorie       | Beschreibung                           |
|---------------------------|--------------------|-----------------------------------------|
| Alter bei Diagnose        | 20-29              | (Angabe in Jahren)                      |
|                           | 30-39              |                                         |
|                           | 40-49              |                                         |
|                           | 50-59              |                                         |
|                           | 60-69              |                                         |
|                           | >=70               |                                         |
|                           | Mittelwert (STABW)  | (Angabe in Jahren)                      |
|                           | Median (IQR)        |                                         |
|                           | Range (min, max)    |                                         |
|                           | Fehlend            |                                         |
| Alter beim Studieneinschluss | Mittelwert (STABW)  | (Angabe in Jahren)                      |
|                           | Median (IQR)        |                                         |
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
| Chemotherapie erhalten    | Ja                 |                                         |
|                           | Nein               |                                         |
| Andere Krebstherapie erhalten | Ja              |                                         |
|                           | Nein               |                                         |
| Sonstige Medikation       | Ja                 |                                         |
|                           | Nein               |                                         |



### Tabelle 2. Patientencharakteristika nach dem Komorbiditäts-Status

| Patientenmerkmal          | Subkategorie       | Subgruppe mit Komorbidität | Subgruppe ohne Komorbidität |
|---------------------------|--------------------|-----------------------------|-----------------------------|
| Alter bei Diagnose        | 20-29              |                             |                             |
|                           | 30-39              |                             |                             |
|                           | 40-49              |                             |                             |
|                           | 50-59              |                             |                             |
|                           | 60-69              |                             |                             |
|                           | >=70               |                             |                             |
|                           | Mittelwert (STABW)  |                             |                             |
|                           | Median (IQR)        |                             |                             |
|                           | Range (min, max)    |                             |                             |
|                           | Fehlend            |                             |                             |
| Alter beim Studieneinschluss | Mittelwert (STABW)  |                             |                             |
|                           | Median (IQR)        |                             |                             |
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

### Tabelle 4: Altersbedingte QoL-Analyse

| Vergleichsgruppen                      | Alter < 70 | Alter >=70| p-Wert  |
|----------------------------------------|-----------------------------|-------------------------------|-----------------------------------------|
|                    | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |

### Tabelle 5: Ethnisch-bedingte QoL-Analyse

| Vergleichsgruppen                            | hispanisch | nicht-hispanisch | p-Wert|
|----------------------------------------------|--------------------------------------|--------------------------------------------|-----------------------------------------|
|  | Mittelwert (QoL, hispanisch) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |

### Tabelle 6: Geschlechtsspezifische QoL-Analyse

| Vergleichsgruppen                            | Weiblich | Männlich | p-Wert |
|----------------------------------------------|-----------------------------------|------------------------------------|-----------------------------------------|
|              | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |

### Tabelle 7: Einfluss von Chemotherapie auf QoL

| Vergleichsgruppen                       | mit Chemo | ohne Chemo| p-Wert |
|-----------------------------------------|------------------------------------|--------------------------------------|-----------------------------------------|
|            | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW |T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |
 
### Tabelle 8: Einfluss nicht-Krebs-bedingter Medikamente auf QoL

| Vergleichsgruppen                                       | mit Med | ohne Med| p-Wert|
|--------------------------------------------------------|-----------------------------------|-------------------------------------|-----------------------------------------|
|           | Mittelwert (QoL) ± STABW | Mittelwert (QoL) ± STABW | T-Tests/Mann-Whitney U-Tests |
| QoL (erster nach Diagnose) |  |  | |
| QoL (letzter dokumentierter) |  |  | |

### Tabelle 9: Komorbiditäten

| Komorbiditäten     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Coronary Heart Disease                       |        |     
|    Atrial Fibrillation                       |        |     
|    Cardiac Arrest                       |        |     
|    History of cardiac arrest (situation)                       |        |     
|    Stroke                       |        |     
|    Myocardial Infarction                       |        |   
|    History of myocardial infarction (situation)  |        |    

### Tabelle 10: Chemotherapien

| Chemotherapien     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Epirubicin Hydrochloride                       |        |     
|    Cyclophosphamide                       |        |     
|    Paclitaxel                       |        |     


### Tabelle 11: Zielgerichtete Tumortherapien

| Therapie     | N (%)                 |    
|--------------------------------------------------------|-----------------------------------|
|    Anastrozole (AI)                       |        |     
|    Trastuzumab (anti-HER2 antibody)                      |        |     
|    Palbociclib (CDK4/6 inhibitor)                       |        |   
|    Tamoxifen (SERM)                       |        |  
|    Abemaciclib (CDK4/6 inhibitor) / Verzenio                       |        |  


### Tabelle 12: Sonstige Medikation

| Sonstige Medikation       | N (%)                 |                                         |
|                           |              |                                         |
|                           |              |                                         |
|                           |              |                                         |
|                           |              |                                         |
|                           |              |                                         |
|                           |              |                                         |
|                           |              |                                         |
"Clopidogrel 75 MG Oral Tablet"	""	""
"Simvastatin 20 MG Oral Tablet"	""	""
"Amlodipine 5 MG Oral Tablet"	""	""
"Nitroglycerin 0.4 MG/ACTUAT Mucosal Spray"	""	""
"Warfarin Sodium 5 MG Oral Tablet"	""	""
"Verapamil Hydrochloride 40 MG"	""	""
"Digoxin 0.125 MG Oral Tablet"	""	""
"1 ML Epinephrine 1 MG/ML Injection"	""	""
"3 ML Amiodarone hydrocholoride 50 MG/ML Prefilled Syringe"	""	""
"Atropine Sulfate 1 MG/ML Injectable Solution"	""	""
"Alteplase 100 MG Injection"	""	""
"Atorvastatin 80 MG Oral Tablet"	""	""
"Captopril 25 MG Oral Tablet"	""	""

# Abbildungen