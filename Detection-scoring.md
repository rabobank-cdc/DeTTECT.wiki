Blue ATT&CK describes seven scores for detection. A score may not always be a perfect fit. Use the score that fits the best. The scores are explained in two tables:
-  [Description](Detection-scoring#Detection-scores)
-  [Detection scores by aspects](Detection-scoring#Detection-scores-by-aspects)

These scoring tables are also included in the following Excel file: [scoring_table.xlsx](https://github.com/rabobank-cdc/Blue-ATTACK/raw/master/scoring_table.xlsx).

## Detection scores

|Score|Score name|Description|
|---|---|---|
|-1|None|No detection.|
|0|Forensics / context|No detection, but the technique is being logged for forensic purposes and can be used to provide context.|
|1|Basic|Detection is in place using a basic signature to detect a specific part(s) of the technique’s procedures. Therefore, only a very small number of aspects of the technique are covered. Hence number of false negatives is high and possible (but not necessarily) a high false positive rate. Detection is possibly not real time.|
|2|Fair|The detection no longer only relies on a basic signature but makes use of a (correlation) rule to cover more aspects of the technique's procedures. Therefore, the number of false negatives is lower compared to "1/Poor" but may still be significant. False positives may still be present. Detection is possibly not real time.|
|3|Good|Effective in detecting malicious use of the technique by making use of more complex analytics. Many known aspects of the technique's procedures are covered. Bypassing detection by means of evasion and obfuscation could be possible. False negatives are present. False positives may still be present but are easy to recognize and can possibly be filtered out. Detection is real time.|
|4|Very good|Very effective in detecting malicious use of the technique in real time by covering almost all known aspects of the technique's procedures. Bypassing detection by means of evasion and obfuscation methods is harder compared to level "3/good". The number of false negatives is low but could be present. False positives may still be present but are easy to recognize and can possibly be filtered out.|
|5|Excellent|Same level of detection as level "4/very good" with one exception: all known aspects of the technique's procedures are covered. Therefore, the number of false negatives is lower compared to level "4/very good".|

## Detection scores by aspects

|Score|Score name|Degree of detection|Timing|Coverage of the technique|Opportunities to bypass detection|False Negatives|False Positives|
|---|---|---|---|---|---|---|---|
|-1|None|None|N/A|None|N/A|N/A|N/A|
|0|Forensics / context|None|Possibly not real time|None|N/A|N/A|N/A|
|1|Basic|Signature based|Possibly not real time|Small number of aspects of the technique|Bypassing (evasion/obfuscation) could be possible|High|Possibly high|
|2|Fair|(Correlation) rule(s)|Possibly not real time|More aspects of the technique compared to "1/Basic"|Bypassing (evasion/obfuscation) could be possible|Less high|May be present|
|3|Good|More complex analytics|Real time|Many known aspects of the technique|Bypassing (evasion/obfuscation) could be possible|Present|May be present but are easy to recognize and can possibly be filtered out.|
|4|Very good|More complex analytics|Real time|Almost all known aspects of the technique|Bypassing (evasion/obfuscation) is hard|Low|May be present but are easy to recognize and can possibly be filtered out.|
|5|Excellent|More complex analytics|Real time|All known aspects of the technique|Bypassing (evasion/obfuscation) is hard|Very low|May be present but are easy to recognize and can possibly be filtered out.|