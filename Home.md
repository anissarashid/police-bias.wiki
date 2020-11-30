# Police Bias Algorithm Methodology
The police bias diagnostic score was calculated using a racial bias score and an excessive force score. The diagnostic score is a product of the sum of the racial bias score and excessive force score converted into percentages. 

## Racial Bias Score Calculation
### Data Collection
The total population and the racial makeup of the population in a city are collected using census data and census population estimates from 2016 to 2019. Traffic stop data according to racial makeup is collected over the same time period. We chose to use traffic stop data because these types of interactions between police officers and civilians are the most confrontational and intentional. The officer must make the active choice to stop an individual’s vehicle and the inevitable face to face interaction.

### Arrest Disparities By Stop and Race 
We calculated the ratio of stops according to racial makeup for each racial group. 

We then calculated the logit of these ratios. Then, we found the difference between all people of color z-scores to white z-scores to determine if the racial makeup of stop data matched the racial makeup of the city. In other words, how great is the arrest disparity for people of color in relation to a larger white population in a city? 

### Standardizing the Racial Bias Z-Score
After completing these calculations, we standardize the scores by subtracting from the mean logit score for the racial group of that city and then dividing by the standard deviation of the racial group of that city. The final racial bias z-score is calculated as an average of the four racial groups’ racial bias z-scores for the city for that year.

We converted these racial bias z-scores to percentages using the survival function of the normal distribution. This returned p-values, that allowed us to determine whether the difference between white and nonwhite stops is statistically significant. A small p-value indicates that there is a low probability of the observed difference happening under the null hypothesis, that says there is no difference, and that the racial bias in this police department is statistically significant.

In a perfect, equal world, we would expect the racial bias score to be close to 0. The larger the z-score, the greater difference is between arrests by race, indicating racial bias in the police department. A smaller z score indicates that the difference between arrests according to race is small, so there is no racial bias in the police department. A negative z score indicates that more white people than people of color are being arrested for stops, indicating racial bias in the police department.

## Excessive Force Score Calculation
### Data Collection
We collected data on complaints and reports of excessive force from civilians to police departments and examined the racial makeup of the excessive force reports. 

### Creating a Binomial
To calculate a score for excessive force, we determined that to quantify “excessive force,” we would determine whether the probability of being treated with excessive force if a civilian is white is the same as the probability of being treated with excessive force if a civilian is not white. We used a binomial distribution with n being the number of arrests from stop data in the city population and p being the probability of being treated with excessive force given a civilian is white.

### Calculating Excessive Force Z-Scores Across Different Groups
We used the difference between two binomial distributions to calculate the z score and determine whether the difference between excessive force for white and non-white civilians is statistically significant. 

We first calculated the probability of being treated with excessive force by taking the difference between use of force incidents and the number of traffic stops.

The first binomial distribution sets n equal to the number of traffic stops on a non-white racial group, and p equal to the probability of use of force on white civilians. The second binomial distribution uses the same n, equal to the number of traffic stops on a non-white racial group, and p equal to the probability of use of force on a non-white racial group.

A key assumption we make is that these two binomial distributions are independent. We then compute the following hypothesis test to see if the difference between these distributions is statistically significant. The example below shows the hypothesis test for use of force on Black civilians.

After calculating the z-score for each racial group in each year, we converted these scores to p-values so that we could compare the excessive force score easily with the racial bias score. A low p-value indicates a low probability that the observed difference in excessive force likelihood is due to chance.
 
Finally, we take the average of the percentages in each year, which is the designated excessive force score for that city and year.

## Diagnostic Score Calculation
Lastly, we take the average between the racial bias p-values and excessive force p-values to get the diagnostic score for each year.
