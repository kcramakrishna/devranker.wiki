Background
----------
It is quite challenging to derive meaningful numbers from developer contributions. Software code quality tends to be more important than code quantity. Also, how do you quantify clear, readable, maintainable code? We understood that we will not be able to capture these perfectly and took up an approach which we hope is a good compromise.
Here are the kind of assumptions we made:
1. Code reviews ensure some basic code quality and will weed out blatantly bad code.
1. PR rejections is a proxy for developers submitting bad quality code

Approach
---------
We will define a set of relevant metrics for each developer from commit data and metadata. Some metrics will be directly read from each commit metadata (LOC, no. of files, comments), some will be derived for that commit (Eg. complexity) and some metrics will be based on commit history of the developer (No. of bugs, code churn, consistency etc.)

To begin with we hope to achieve a few outputs: 
1. Assess individual developer contribution since start of the project
1. Individual developer contributions on a weekly and monthly basis
1. Individual developer contributions over a specified time period
1. Classify a developer into skill categories: Beginner, Novice, Intermediate, Advanced and Expert - Note: This classification of the same developer can change based on time period considered.
1. Classify a developer into categories based on quantum of contribution - Desultory? Contributor, Engaged, Champion. Note: This classification of the same developer can change based on time period considered.
  
Metrics
--------
Here are the list of developer commit metrics that we think make sense and we should be measuring either directly or via proxies. 
1. (Per commit) LOC, number of files modified
1. Code complexity of the above code
1. Comments - Size and quality - Inline comments as well as commit notes
1. Bugs found per developer over the history of the project (or the period under consideration). 
1. Code churn per developer - aka Stability of code, This is also a proxy for Technical debt
1. Developer Team work - i.e how is a team member helping other people to become more productive? We need to be able to use a proxy like 'participation in mailing list or forums' or 'comments in PR rejections' etc. We currently do not have clarity on how to define this and hence will ignore this for now.  
1. Automated unit testing, - We would like to measure this i.e number of self-test in the code but we are not sure how to do this. We also expect bad code to be rejected at Code review stage. We will ignore this feature for now.
1. Frequency of Pull request rejections - This can be a good metric to see the progress in maturity of a developer. We would expect a novice developer to have a lot of rejections and over time, rejections become lesser until he gets push/commit access. 
1. We debated whether "No of issues/tickets closed" should be one of the metrics for the model. It does not seem to be important since we have LOC/no. of files etc. We are ignoring this feature for now.
1. Consistency - We debated if consistency of contributions should be a feature for our model. Consistency as defined by regularity and size of commits. Since we are assessing 'contributions' to a project, this does not seem important since we are considering all historical contributions. On the other hand, consistency is what keeps projects healthy and hence consistent developers are important. We decided to ignore this for now but we should debate this further for future versions. 

## [Solution Approach](https://github.com/kcramakrishna/cg/wiki/Solution-Approach)

## [Impact of churn](https://github.com/kcramakrishna/cg/wiki/How-do-we-look-at-churn%3F)