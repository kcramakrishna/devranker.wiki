Initial research
-----------------
Here are some links which talk about measuring developer productivity:
* https://softwareengineering.stackexchange.com/questions/62817/how-should-developer-performance-be-measured
* https://hackernoon.com/measure-a-developers-impact-e2e18593ac79
* https://medium.com/@yupyork/the-best-developer-performance-metrics-6295ea8d87c0
* https://www.pluralsight.com/blog/teams/5-developer-metrics-every-software-manager-should-care-about
* https://venturebeat.com/2016/06/04/the-way-we-evaluate-developer-performance-is-broken/
* https://www.quora.com/Is-there-any-analytics-tool-for-GitHub
* https://www.ibm.com/garage/method/practices/learn/developer-analytics/overview
* https://developer.github.com/v3/libraries/
* https://developer.github.com/v3/
* https://medium.com/civis-analytics/predicting-code-bug-risk-with-git-metadata-bc0b675ad28f
* https://github.com/hinnefe2/gitrisky
* https://lqchen.github.io/COMPSAC18_commits.pdf


Metrics being used
-----------------------
Based on these and also our own experience of a couple of decades in software engineering, the following 'features' are being measured for the assessment.
Initial iteration:
1. LOC (and number of files per commit or timeframe)
1. Complexity - (https://github.com/terryyin/lizard) 
1. Comments - Inline comments as well as commit notes
1. Bugs found in a developers code over a decent enough time period. 
1. Stability of code from a developer - aka Code churn, Longevity of Code (also a proxy for Tech debt)
1. Frequency of Pull request rejections.
1. Consistency - LOC committed per week and per month

Metrics which need to be debated and defined: 
1. Helpful to other developers - Participation in mailing lists
1. Deprecated assuming that Code review will filter this out: Automated unit testing,
1. No of issues/tickets closed.
1. avg. FPs delivered per week ?

Other tools and libraries which we used or were inspired by
------------------------------------------------------------
* https://chaoss.community/
* https://chaoss.github.io/grimoirelab-tutorial/
* https://cregit.linuxsources.org/
* https://github.com/ishepard/pydriller

We found that 'grimoirelab' project had mature engineering and 'pydriller' was pretty good at giving us fine grained metadata info from git suitable for our purposes.
We tried both and decided to work with 'pydriller' to begin with and build our solution and then explore if we can 'import' this solution to girmoirelab.
If you are testing out grimoirelab, we recommend using the docker approach (or a separate environment in python). https://github.com/chaoss/grimoirelab/blob/master/docker/README.md
Here is the pip version for your virtual environment: https://pypi.org/project/grimoirelab/

Notes on DMM
--------------
1. https://pydriller.readthedocs.io/en/latest/deltamaintainability.html#id1
1. https://pure.tudelft.nl/portal/en/publications/the-delta-maintainability-model-measuring-maintainability-of-finegrained-code-changes(6ff67dee-2781-47d7-916f-bd36c5b61beb).html
1. https://pure.tudelft.nl/portal/files/53625004/deltamaintainability.pdf

