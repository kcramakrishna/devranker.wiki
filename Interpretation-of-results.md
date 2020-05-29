Desired output
--------------
This needs further discussion but here are the initial thoughts.
We want to be able to achieve at least 2 well defined outputs:
1. Assign a 'numeric score' to the contributions of a developer for an arbitrarily defined time period.
2. Classify a developer into a group based on the developer contributions. 
Groups are of 2 types:
a. Based on skill (quality of commits?): Newbie, Novice, Proficient, Expert
b. Based on quantity (and regularity?) of contributions: Rare, Occasional, Regular, Prolific, Pillar  
   
Reliability of the predictions/classifications 
----------------------------------------------
Most predictions and classification outputted by the tool will be based on pretrained models. We will be training the models from know projects (hopefully all public on github) and these models will be updated periodically as and when we add more projects for training.
This implies that the predictions and classifications will be largely standardised based on (global) github data. 

How do the scores reflect developer contribution and/or skill levels
----------------------------------------------------------------------
Since this tool predicts/classifies Developer commits over specified a time period, prediction/classification for same developer may vary based on the time period under consideration. 
1. Short time periods (weekly/monthly) will be more accurate in quantum of contributions  
1. Larger time periods (qrtrly/annual) will be more accurate in predicting skill levels. 
1. Much longer time periods of multiple years can be used to assess quantum of developer contribution as well as developer skill evolution. This should not be used to asses developer skill level as developers become both more skilled and more productive over time. 

More to be added when a Beta release is made