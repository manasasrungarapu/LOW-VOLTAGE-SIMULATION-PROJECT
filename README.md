SWYNEX TECHNOLOGY INTERN (ID-SWX-2026-007617)

In my task 1 project, i defined low - voltage DC Circuit requirements and units using a 24 record synthetic dataset. I kept the original inputs untouched , built a reproducible series - circuit validation workflow using ohm's law and verified it against normal , missing input and constraint violation cases documenting all assumptions , limitations and test evidence. 

Tools used : Python 3 standard library ( CSV , statistics ) in a local sandbox environment 

Steps performance : 

i.Read practice-data.csv and data-dictionary.csv without modifying the original input files 
ii.Defination educational low voltage DC requirements , units , ranges and missing - value rules
iii.Validation all 24 records ( 24/24 VALID) and calculated drived series circuit outputs in working-output.csv
 iv.Excuted 3 required validation tests ( 1 real record + 2 clearly labled synthetic edge cases ) and logged expected results , observed results, pass/fail status and evidence in validation-results.csv

Assumptions : 

i.Steady state DC conditions , ideal voltage source with zero internal impedance 
ii.Component tolerance ( tolerance_pct ) is documented and validated as an input constraint ( nominal calculations use stated values ) 
iii.No missing values are imputed , averaged or replaced with zero 

Limitations : 

i.Uses an idealised DC linear model ( ignored temperature drift , wire resistance,power ratings , reactive/AC effects and worst case tolerance corners
ii.Educational upper limits ( 24v DC , 10% tolerance ) are chosen not safety limits
