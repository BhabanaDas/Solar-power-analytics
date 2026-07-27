========================================================================
SYNTECH 2026 - SOLAR POWER OUTPUT PREDICTION WORKFLOW
Submission File: README.txt
========================================================================

1. OVERVIEW
------------------------------------------------------------------------
This project contains an automated machine learning workflow built in 
Altair AI Studio (formerly RapidMiner Studio) to predict solar AC Power 
output using merged operational plant logs and meteorological sensor data.

2. SOFTWARE & ENVIRONMENT REQUIREMENTS
------------------------------------------------------------------------
- Software: Altair AI Studio (Educational / General Version 2026.1.1)
- Platform: Windows 10 / 11
- Core Operators Used: Join, Filter Examples, Replace Missing Values, 
  Normalize, Set Role, Split Data, Random Forest, Apply Model, Performance, 
  Write CSV

3. INSTRUCTIONS TO EXECUTE THE WORKFLOW (.rmp)
------------------------------------------------------------------------
Step 1: Launch Altair AI Studio.
Step 2: Ensure the input CSV files ('generation_data.csv' and 
        'weather_sensor_data.csv') are stored in your working folder.
Step 3: In Altair AI Studio, go to File -> Import Process... and select 
        'Solar_Power_Prediction.rmp'.
Step 4: If prompted, update the path in the 'Read CSV' operators to point 
        to the input datasets on your local drive.
Step 5: Press F6 or click the Blue Play Button (top toolbar) to execute.
Step 6: Output predictions will automatically be exported as 
        'Predictions_Output.csv' in your project directory, and performance 
        charts will load in the Results perspective.

4. SUBMISSION PACKAGE CONTENTS
------------------------------------------------------------------------
- Solar_Power_Prediction.rmp  : Complete Altair AI Studio executable process.
- Project_Report.pdf          : Technical report detailing data prep, pipeline, 
                                and results.
- Presentation.pptx           : Summary deck outlining the project approach.
- Predictions_Output.csv      : Model predictions generated on test data.
- README.txt                  : Process execution instructions.

========================================================================