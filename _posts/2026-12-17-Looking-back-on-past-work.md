One of my favourite quotes from any scientist is from the great physicist and mathematician Emmy Noether. When asked about her thesis and some of her early papers, she described the work as 

> crap

Obviously, I like this quote because I have an immature sense of humour and famous-scientist-says-bad-word is funny, but there is also a deeper reason. If we are to learn, grow and develop as people it's inevitable that we'll look back on what we did in the past and think it's subpar, poorly thought out, lacking or indeed, crap. Have you ever reflected on some decision you made and wondered what on earth you were thinking, or looked at an assignment or paper you wrote and cringed at your naivety? Other than the discomfort you feel, you should feel a sense of pride that you are a better, more capable person now. That is at least what I am trying to tell myself because I would like to share my own example with you here.

Strictly Come Dancing is a Saturday night entertainment show that's on at this time of year in the UK (if you're in another part of the world you might be familiar with the show format; it's called Dancing With the Stars outside the UK). Celebrities with no experience of ballroom or latin dancing partner with a professional dancer who teaches them to dance. Each week they perform a routine in a different style and are given scores by a panel of expert judges. Then the public vote for their favourites, and the bottom two dance again in a dance off, with one couple eliminated each week. Back in the heady days of 2021 I wrote some tweets and did some modelling of the judges scores and the probability of being in the dance off, and while some of it was completely fine, other parts of that analysis were crap. I've revisited this and updated the dataset to include all complete seasons.

I used multilevel linear regression to model the judges scores, and multilevel logistic regression to model the chance of being in the dance off. Not bad choices you might think, but the big mistake I made was not looking at the distribution of the outcome.

![judges score outcome distribution](https://raw.githubusercontent.com/jim-rafferty/jim-rafferty.github.io/refs/heads/main/_images/blog_outcome.png)

Clearly, this is not going to be modelled well using a normal distribution. I did check to see if the residuals were normally distributed (they were not, but at that point I'd tried one thing and run out of ideas!). At that time I hadn't learned about Bayesian statistics, which makes modelling variables that don't fit the conventional regression models a lot easier. The outcome shown above clearly has a lot of skew, so a reasonable choice of outcome distribution should allow for that. We also have a constrained (more or less) continuous variable here, because the judges scores have a maximum value of 40 - 4 judges each scoring out of 10. Rescaling the scores to the range [0, 1] allows us to use the beta distribution. Beta regression is relatively rare in frequentist framework. I am aware of an [R package that does it](https://www.rdocumentation.org/packages/betareg/versions/3.2-6/topics/betareg), but I'm using a Bayesian model in [Bambi](https://bambinos.github.io/bambi/) here. The multilevel structure choices I made still make reasonable sense to me - the multilevel group was series, with a random intercept and a random gradient for the week (allowing different series to have different rates of improvement).

The posterior predictive check looks pretty good.

![posterior predictive distribution for judges score model](https://raw.githubusercontent.com/jim-rafferty/jim-rafferty.github.io/refs/heads/main/_images/blog_ppd.png)

The expected response (ie, the score) for a dancer with all the covariates set to zero, ie in the first week, 1st in the order, at the mean age, Male, white ballroom dance is 19 points. Women get an average of 1.9 points more than men, non-white celebrities an average of 1.2 points more than white celebrities and Latin dances earn 2.2 points less than ballroom dances. There are non-trivial credible intervals around these numbers, of course.

Another quite interesting finding is that the overall scores for each series don't show much of a trend, but the rate of improvement for each series is improving, perhaps because the pro dancers are learning about the specific teaching requirements for the show? Or perhaps because the celebrities are coming in better prepared?

![forest plot of random intercept and gradient grouped on series](https://raw.githubusercontent.com/jim-rafferty/jim-rafferty.github.io/refs/heads/main/_images/blog_forest.png)

The BBC does not release data on the order of the public vote. Only which couples were in the bottom two following the combined judges scores and public vote. With this information, logistic regression is still a decent choice for a modelling approach. It is _probably_ possible to deterministically adjust out the effect of the judges scores on the dance off probability as I think the BBC has published some information on how that process works, but I simply adjusted for the judges score in the model. Because the people in the dance off will score better as the season goes on, we include a random effect for the week.

Despite getting higher scores from the judges, women are 21% more likely to be in the dance off than men, and non-white celebrities are an astonishing 95% more likely to be in the dance off than white celebrities.

You can see the [full analysis here.](https://github.com/jim-rafferty/strictly-regression)