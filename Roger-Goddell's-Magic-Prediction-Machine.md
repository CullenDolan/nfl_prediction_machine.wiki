Welcome to the chipy_project wiki!
# Blog 1
## What do I want to accomplish by doing this program?
For the past year, I have been very interested in data science, analytics, Python, and any other buzzword you can think of related to the field. My end goal is to gain this experience and apply this knowledge to my current job, or find a new job that will allow me to use these skills. After what feels like a long time working in my current role, I found myself most interested in using data to solve problems. So I will consider this a success if i complete the following:
* build momentum to sustain the skill and interest in improving my skills after the program is over
* follow through with a full project
* use pandas to combine various data sets, matplotlib to visualize data, and sklearn to make predictions

##Problem Statement
Can I use machine learning to predict if an NFL game will score more or less total points than the line set on gambling sites?
Add

## What is my project?
### Background
The NFL is a massive business and there are many forms of gambling, from fantasy football to betting on games, and in-game betting. The American gambling association estimated that there was over $2.5 billion in legal NFL gambling and potentially hundreds of billions (emphasis on the B) in illegal gambling. The NFL is also extremely well documented with lots of public data available for use and several studies performed to determine market efficiency of these markets. 

One very specific type of gambling is betting the over/under of total points score. For example loss that the Chicago Bears suffered to the Green Bay Packers earlier this month ended with the score of 24-23 in Green Bay's favor. The over/under betting line set by various gambling sites was set at 45, so 24 + 23 = 47 and 47 is great than 45, so if you picked the over, than you would have won.


### Data Gathering
Kaggle has a very good data set without outcomes dating all the way back to 1966. Not all of the data is complete and the betting data is not capture until the late 80s but this will be my primary starting point for data collection.

Additionally, I plan to use summary statistics of each team by year that will potentially be added as variable  from NFL.com

One consideration is related to how the game has changed over the years, and if there would be any significant variability over time on scoring, plays, field/weather conditions that may impact the outcomes. Anecdotally, football has transition to a fast paced, high scoring game, with more pass plays than run plays, but the data may show something different.

https://www.kaggle.com/tobycrabtree/nfl-scores-and-betting-data
Not easy, would have to go by team and try to manually copy 
https://www.oddsshark.com/nfl/database

### Key Variable
QBR, wins, losses, points to date, location, weather, week of the season, defense ppg, offense ppg, pass/run breakdown,