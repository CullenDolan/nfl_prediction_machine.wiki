Welcome to the chipy_project wiki!
# Blog 1
## What do I want to accomplish by doing this program?
For the past year, I have been very interested in data science, analytics, Python, and any other buzzword you can think of related to the field. My end goal is to gain this experience and apply this knowledge to my current job, or find a new job that will allow me to use these skills. After what feels like a long time working in my current role, I found myself most interested in using data to solve problems. So I will consider this a success if i complete the following:
* build momentum to sustain the skill and interest in improving my skills after the program is over
* follow through with a full project
* apply some knowledge in Python
* come in the top 10 and present
* follow through with the classes

## What is my project?
### Background
Queen of Hearts is a raffle game that is quickly gaining popularity around the Chicago land area that has led to modifying city rules about max prize values. These games are used as fundraisers for various organizations where 50% goes the organization and 50% goes to the winner with several pots going above $1 million. I will not be commenting on the legality or politics of gambling aspects of the game, only some insights on probabilities, chances of winning, etc.

### Rules of Queen of Hearts 
I will pull the rules directly from a Chicago Tribune Article
"The Queen of Hearts game board typically consists of a deck of 52 cards plus two jokers. Each card is hidden in an envelope with a number, one through 54. Players buy raffle tickets, typically for about $1 each, and give each ticket a number they guess corresponds with the envelope that holds the queen of hearts. If their ticket is drawn and they guessed right, they win the jackpot. If no one finds the queen, the game continues, and the pot keeps growing until the next drawing a week later. Jackpots are typically shared with the benefiting charity."

### Data Gathering
Not exactly easy, but most places post some version of results to facebook pages. It would be cool to webscrape but givien my limited knowledge it may take longer. Although setting up a weekly request to pull and clean the data would make it very easy to increase my data sett as the weeks go on.(https://developers.facebook.com/docs/graph-api) Just in case i want to trying scraping

https://www.facebook.com/mcnallyschicago/
https://www.facebook.com/MchenryVfwPost4600/
https://www.facebook.com/pg/collinsville.vfw/posts/?ref=page_internal
https://www.facebook.com/CorkandKerryChicago/

https://math.stackexchange.com/questions/1163347/odds-of-winning-a-two-part-drawing

### Problem Statement Considerations
What is the probability of winning each week?
What is the probability as more people join the raffle?
How many tickets do you have to buy to increase your odds?
Can I set up a simulation of the game with an input of variables (number of contestants, week of the contest, placement of the Queen of Hearts)
graphs showing how the likelihood of finding the queen increases as weeks and numbers of users goes up
None of this has anything to do with prediction it is mostly random


### What data should (can) I collect?
* weeks a game has gone on
* if price increase is known and price of tickets , calculate number of people
* how long until person wins
* cards that are picked / weekly posting
* data I may not have - what spots everyone is picking, exactly how many people played on a given week, where the Q is, 

Redline data prediction on the 
chicago city data meet up - 
getting and prepping the data