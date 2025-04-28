# Prior Art

# [Danielson, 2005, *Testing loads*](http://www.public.iastate.edu/~jessie/PPB/Stats/Testing%20loads.htm)

[Brent J.
Danielson](http://www.public.iastate.edu/~jessie/PPB/Stats/Testing%20loads.htm)
suggests that a practical way to assess and compare precision is to
shoot many 2-shot groups and measure the extreme spread of each.

- When one simply wants to assess whether one sample is more precise
  than another that probability is given by the one-tailed T-test for
  two samples with unequal variance -- i.e., the spreadsheet function
  `=1-TTEST({Sample1},{Sample2},1,3)`.
- Using the same data it is possible to determine the precision
  parameter. It is also noteworthy that the square of the 2-tailed
  T-Test gives the exact confidence range for which the precision
  parameters of two samples do not overlap -- i.e., the probability that
  two samples have different precision parameters is
  `=POWER(1-TTEST({Sample1},{Sample2},2,3), 2)`. This is all illustrated
  using Danielson's own data set in
  <a href="Media:DanielsonExample.xlsx" class="wikilink"
  title="Media:DanielsonExample.xlsx">Media:DanielsonExample.xlsx</a>.

# Gammon, 2017, *Shot Group Statistics for Small Arms Applications*

<a href="Media:Gammon_2017_Shot_Group_Statistics.pdf" class="wikilink"
title="Shot Group Statistics for Small Arms Applications"><em>Shot Group
Statistics for Small Arms Applications</em></a> gives distributions from
Monte Carlo simulation and shows numerous examples of statistical
inference from measurements of extreme spread, mean radius, and radial
standard deviation.

# Grubbs, 1964, *Statistical Measures of Accuracy for Riflemen and Missile Engineers*

<a
href="Media:Statistical_Measures_for_Riflemen_and_Missile_Engineers_-_Grubbs_1964.pdf"
class="wikilink"
title="Statistical Measures of Accuracy for Riflemen and Missile Engineers, Frank E. Grubbs, 1964"><em>Statistical
Measures of Accuracy for Riflemen and Missile Engineers</em>, Frank E.
Grubbs, 1964</a>.

# [Hogema, 2005, *Shot group statistics*](http://sport-shooters-ots.com/various/ballist/sgs/sgs.htm)

[Jeroen
Hogema](http://sport-shooters-ots.com/various/ballist/sgs/sgs.htm)
provides an accessible proof of the equivalence between the symmetric
bivariate normal and Rayleigh distributions. He provides extensive
examples, simulations, and applications to scoring and load selection,
and begins to address the problem of estimating the Rayleigh parameter.

# [Hogema, 2006, *Measuring Precision*](http://sport-shooters-ots.com/various/ballist/precision/Measuring_precision.htm)

[*Picking the most precise ammo,
probably.*](http://sport-shooters-ots.com/various/ballist/precision/Measuring_precision.htm)
Jeroen Hogema:

- Reproduces Leslie’s 1993 results.
- Confirms that for radius measures it is preferable to incorporate all
  data at once, not to break them into separate groups.
- For FOM and ES it is best to generate many groups so as to preserve
  more data points.
- Looks at T-tests for significance and shows very large groups are
  needed to detect statistically meaningful differences.

# Leslie, 1993, *Is "Group Size" the Best Measure of Accuracy?*

<a
href="Media:Is_Group_Size_the_Best_Measure_of_Accuracy_by_J.E._Leslie_III.pdf"
class="wikilink"
title="Is &quot;Group Size&quot; the Best Measure of Accuracy?, John &quot;Jack&quot; E. Leslie III, 1993"><em>Is
"Group Size" the Best Measure of Accuracy?</em>, John "Jack" E. Leslie
III, 1993</a>. Notes:

- Extreme Spread: Maximum distance between any two shots in group. Note
  that this effectively only uses two data points.
- Figure of Merit (FoM): Average of the maximum horizontal group spread
  and the maximum vertical group spread. This uses only 2-4 data points
  depending on the group. Like Diagonal, FoM becomes more efficient than
  Extreme Spread for larger group sizes.
- Mean Radius: Average distance to center of group for all shots.
- Radial Standard Deviation: Sqrt (Horizontal Variance + Vertical
  Variance).
- Found military using RSD and Mean Radius as early as 1918.

His Monte Carlo analysis shows sample RSD to be most efficient predictor
of precision, followed closely by Mean Radius. I.e., they can
distinguish between loads of different inherent precision more
accurately and using fewer sample shots than the other measures.

Note that, like Grubbs, Leslie estimates MR by sampling the mean of
radii. This is less efficient than using the Rayleigh estimator on the
radii, and then
<a href="Closed_Form_Precision#Mean_Radius_.28MR.29" class="wikilink"
title="computing MR based on the sample Rayleigh parameter">computing MR
based on the sample Rayleigh parameter</a>. The latter process is
equally and maximally efficient for all invariant measures that are
products of the Rayleigh parameter σ.

# [Kolbe, 2010, *Group Statistics*](http://www.geoffrey-kolbe.com/articles/rimfire_accuracy/group_statistics.htm)

Attributing the work to <a href="Media:Sitton_1990.pdf" class="wikilink"
title="Sitton et. al., 1990">Sitton et. al., 1990</a>, [Geoffrey
Kolbe](http://www.geoffrey-kolbe.com/articles/rimfire_accuracy/group_statistics.htm)
walks through applied statistics to show how many groups of how many
shots are required to estimate Extreme Spread to within 10% of the true
value with 90% confidence. Using the values from <a
href="Prior_Art#Grubbs.2C_1964.2C_Statistical_Measures_of_Accuracy_for_Riflemen_and_Missile_Engineers"
class="wikilink" title="Grubb&#39;s">Grubb's</a> thousand-iteration
simulations he determines that 7-shot groups are the most efficient for
estimating Extreme Spread.

Running <a href="Range_Statistics#Estimation" class="wikilink"
title="the same analysis">the same analysis</a> with our
<a href="Media:Sigma1RangeStatistics.xls" class="wikilink"
title="million-iteration simulation values">million-iteration simulation
values</a> reveals that 6-shot groups are actually optimal, and not
significantly more so than 5-shot groups.

# [Molon, 2006, *The Trouble With 3-Shot Groups*](http://www.ar15.com/mobile/topic.html?b=3&f=118&t=279218)

[Through an extended forum
thread](http://www.ar15.com/mobile/topic.html?b=3&f=118&t=279218) Molon
offers intuitive explanations and illustrations of the problems with
Extreme Spread samples.

*We have not been able to identify the real person behind that
now-inactive user account. If anyone knows please contact us so we can
give well-deserved credit!*

# Taylor & Grubbs, 1975, *Approximate Probability Distributions for the Extreme Spread*

<a
href="Media:Approximate_Distributions_for_Extreme_Spread_-_Taylor_1975.pdf"
class="wikilink"
title="Approximate Probability Distributions for the Extreme Spread, Taylor &amp; Grubbs, 1975"><em>Approximate
Probability Distributions for the Extreme Spread</em>, Taylor &amp;
Grubbs, 1975</a>: notes that there is no closed-form expression for
<a href="Describing_Precision#Extreme_Spread" class="wikilink"
title="Extreme Spread">Extreme Spread</a>. Uses Monte Carlo simulations
of 10,000 iterations to estimate the first four moments of the
distribution of extreme spread for shot groups of size 3 to 34. Checks
fit against the Chi, LogNormal, and Weibull distributions.

Note that in ![](media/Sigma1RangeStatistics.xls "Sigma1RangeStatistics.xls")
we have generated quantiles and the first four moments for the Extreme
Spread using 1,000,000 iteration simulations for groups of size 2 to
100.
