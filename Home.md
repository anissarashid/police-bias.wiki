# Police Bias Algorithm Methodology
The police bias diagnostic score was calculated using a racial bias score and an excessive force score. The diagnostic score is a product of the sum of the racial bias score and excessive force score. 

## Racial bias score
This is a z-score that represents the difference between the logit scores for traffic stops by race for non-white versus white. The racial bias score is the number of standard deviations this difference is from 0. In a perfect world, this would be 0, a larger z score indicates a larger difference between stops according to race.
The MAX racial bias score column tells us the max racial bias score over all racial groups for each year. 
The AVG racial bias score column just gives the average over multiple z scores, which is difficult to interpret because it is not a z score itself. Better to use max.

## Racial bias percentage
The z-score converted to a p-value.  A small p-value indicates that there is a low probability of the observed difference in traffic stops happening under the null hypothesis, which says any difference is due to chance, and that the racial bias in this police department is statistically significant.
The MIN racial bias percentage column tells us the least likely racial bias score under the null over all racial groups for each year. (corresponds with the max racial bias score).
The AVG racial bias percentage column just gives the average over multiple p values, but again, better to use min.

* large z-score (bias score) -> small p-value (percentage)*

* large z-score -> WORSE racial bias*

* the point on this graph is the racial bias score, the area of the shading is the p-value

## Excessive force score
We used a hypothesis test between two binomial distributions to determine whether the probability of being treated with excessive force is the same for a white versus non-white civilian. The excessive force score is the z score, or test statistic, from this hypothesis test. The larger the z score is, the less likely it is that the probability of excessive force on white and non-white civilians is the same, and indicates that the probability of excessive force is higher for non-white civilians than white civilians.
The MAX excessive force score column tells us the max excessive force score over all racial groups for each year. 
The AVG excessive force score column just gives the average over multiple z scores, which is difficult to interpret because it is not a z score itself. Better to use max.

## Excessive force percentage
Same as before, it is the z-score converted to a p-value. A small p-value indicates that there is a low probability of the observed difference in use of force happening under the null hypothesis, which says any difference is due to chance, and that the excessive force in this police department is statistically significant.
The MIN excessive force percentage column tells us the least likely racial bias score under the null over all racial groups for each year. (corresponds with the max excessive force score).

## Diagnostic Percentage
We first take the average of the p-values of the max racial bias scores and max excessive force scores, because the average of two z-scores alone is not a z-score. This is an averaged percentile of the two most significant racial bias and excessive force scores

## Diagnostic Score
We then convert the diagnostic percentage back to a z-score, to see how many deviations away from 0 the overall racial bias is in a police department. A higher score indicates a higher level of overall bias in the police department
