While we get a lot of data from git commits, we need to be able to get some meaningful interpretation of the data.

'Commit' Centric Approach 
------------------------
Step 1:
Run a clustering algo on all commits and group them into 4-5 groups. Analyse each group to see what are the characteristics of the commits in that group i.e. LOC, ccn etc. Now assign some relative ranking to each of the groups i.e. commits with high ccn and high "no. of files/commit" are ranked higher than commits which are high in comments. 
 
Step 2:
Calculate value for all commits of a particular developer for the specified time period to arrive at a score.


Known Developer approach
------------------------  
Step 1:
Consider a project where all developers are known and we have enough experience if their contributions. We classify them into 4-5 categories based on our general impressions. 

Step 2:
We take the commit feature set for each developer and train a model until the developer commit data sets match up with the classification of the known developers. 
 
Note: We are still working on eliciting relevant features from the commit data. Once we have relevant features, we should able to experiment with above approaches to see what they throw up.