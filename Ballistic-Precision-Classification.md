# Ballistic Precision Classification

## Introduction

Ballistic Precision Classification™ is a mathematically rigorous system
for describing and understanding the precision of ballistic tools like
rifles. It provides information that is:

- Useful and easy for consumers to understand
- Straightforward for enthusiasts and builders to calculate
- Statistically sound enough for experts to validate

*For more background see
<a href="Why_BPC" class="wikilink" title="Why BPC">Why BPC</a>.*

All firearms and components can be assigned a Ballistic Precision Class™
(BPC™), which fully characterizes their accuracy potential. Lower
numbers are better. In practice, the lowest possible BPC is 1. (A
theoretically perfect rifle system that always puts every shot through
the same hole would be BPC 0.)

Behind the scenes, BPC is defined by a single statistical parameter
known as sigma (σ). Using <a
href="Closed_Form_Precision#Symmetric_Bivariate_Normal_Shots_Imply_Rayleigh_Distributed_Distances"
class="wikilink" title="the associated statistical model">the associated
statistical model</a> (known as the Rayleigh distribution),
statisticians can not only determine the BPC for a particular gun or
component, but also compute its expected shooting precision.[^1]

<table>
<thead>
<tr>
<th><p>BPC™</p></th>
<th><p>Sigma (σ)</p></th>
<th><p>Typical examples</p></th>
<th><p>Shots within<br />
¼ MOA radius</p></th>
<th><p>Shots within<br />
½ MOA radius</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Class 1</p></td>
<td><p>&lt; 0.1MOA</p></td>
<td><p>Rail guns</p></td>
<td><p>96%</p></td>
<td><p>100%</p></td>
</tr>
<tr>
<td><p>Class 2</p></td>
<td><p>&lt; 0.2MOA</p></td>
<td><p>Benchrest guns</p></td>
<td><p>54%</p></td>
<td><p>96%</p></td>
</tr>
<tr>
<td><p>Class 3</p></td>
<td><p>&lt; 0.3MOA</p></td>
<td><p>Mil-spec for PSR</p></td>
<td><p>29%</p></td>
<td><p>75%</p></td>
</tr>
<tr>
<td><p>Class 4</p></td>
<td><p>&lt; 0.4MOA</p></td>
<td><p>Competitive auto-loaders</p></td>
<td><p>18%</p></td>
<td><p>54%</p></td>
</tr>
<tr>
<td><p>Class 5</p></td>
<td><p>&lt; 0.5MOA</p></td>
<td><p>Mil-spec for M110 and M24</p></td>
<td><p>12%</p></td>
<td><p>39%</p></td>
</tr>
<tr>
<td><p>Class 6</p></td>
<td><p>&lt; 0.6MOA</p></td>
<td><p>Mil-spec for infantry rifles and ammo</p></td>
<td><p>8%</p></td>
<td><p>29%</p></td>
</tr>
</tbody>
</table>

We can also generate the expected values of more familiar measures, like
the extreme spread of a 3- or 5-shot group:

<table>
<thead>
<tr>
<th><p>BPC™</p></th>
<th><p>5-shot Groups<br />
⌀ &lt; 1MOA</p></th>
<th><p>Median 5-shot<br />
Group Spread</p></th>
<th><p>3-shot Groups<br />
⌀ &lt; 1MOA</p></th>
<th><p>Median 3-shot<br />
Group Spread</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Class 1</p></td>
<td><p>100%</p></td>
<td><p>0.3MOA</p></td>
<td><p>100%</p></td>
<td><p>0.2MOA</p></td>
</tr>
<tr>
<td><p>Class 2</p></td>
<td><p>98%</p></td>
<td><p>0.6MOA</p></td>
<td><p>99%</p></td>
<td><p>0.5MOA</p></td>
</tr>
<tr>
<td><p>Class 3</p></td>
<td><p>65%</p></td>
<td><p>0.9MOA</p></td>
<td><p>85%</p></td>
<td><p>0.7MOA</p></td>
</tr>
<tr>
<td><p>Class 4</p></td>
<td><p>26%</p></td>
<td><p>1.2MOA</p></td>
<td><p>57%</p></td>
<td><p>0.9MOA</p></td>
</tr>
<tr>
<td><p>Class 5</p></td>
<td><p>9%</p></td>
<td><p>1.5MOA</p></td>
<td><p>35%</p></td>
<td><p>1.2MOA</p></td>
</tr>
<tr>
<td><p>Class 6</p></td>
<td><p>3%</p></td>
<td><p>1.8MOA</p></td>
<td><p>21%</p></td>
<td><p>1.4MOA</p></td>
</tr>
</tbody>
</table>

### Understanding MOA

Accuracy is described in
<a href="Angular_Size" class="wikilink" title="angular terms">angular
terms</a>, most commonly using the unit "Minute of Arc" (MOA). One arc
minute spans 1.047" at 100 yards. Rifle shooters often practice on 100
yard targets, and so they often think in terms of how wide their groups
are at 100 yards. People often just round it off and think of 1 MOA as
"one inch at 100 yards."

In the absence of an atmosphere, the angular precision measured at one
distance would be valid at all other distances. I.e., a 1" group at 100
yards would measure 5" at 500 yards. However, in reality the effects of
wind and drag (which, together with gravity, accentuates variations in
muzzle velocity) will only increase the angular spread of ballistic
groups as distance increases. Therefore, **in practice one should expect
worse-than-advertised accuracy when shooting at longer distances**. The
distance at which atmosphere begins to significantly affect precision
depends on a bullet’s muzzle velocity and ballistic coefficient. For
high-power rifles this is usually beyond 100 yards. Guns shooting
subsonic projectiles can begin to suffer after just 25 yards.

### Nomenclature

BPC™ is only meaningful when it conforms to established terms and
conventions. BPC must be determined by testing in accordance with
<a href="#Protocol" class="wikilink" title="the BPC Protocol">the BPC
Protocol</a> described in this document.

Ballistic Precision Classification™ must be supported by the following
descriptive parameters:

1.  Product tested. (Any component, or group of components, associated
    with accuracy can be tested.)
2.  Configuration tested. This must include the following details:
    1.  Barrel length, material, profile, rifling.  
        (E.g., *20" stainless 1" bull contour with 6-land 1:10"-twist
        cut rifling*.)
    2.  Receiver, action, and feed mechanism.  
        (E.g., *AR-10 magazine-fed semi-automatic*.)
    3.  Ammunition.
        1.  If commercial this must include brand, model, and lot.  
            (E.g., *Federal GM308M Lot#214374H077*.)
        2.  If custom, this must list component and load formula.  
            (E.g., *Lapua .308 full-sized brass, WLR primer, 168gr SMK,
            44gr Varget, 2.800" COAL*.)
3.  Confidence in BPC. When not conspicuously mentioned, it is assumed
    that the upper **90%** confidence value of sigma is referenced for
    BPC.

BPC measures are intentionally kept somewhat coarse. Care should be
taken to avoid suggesting more than two significant digits of precision.
For example, even after shooting 20 rounds through a gun,
<a href="Closed_Form_Precision#How_large_a_sample_do_we_need.3F"
class="wikilink"
title="the 80% confidence interval on the precision estimate typically spans 0.9-1.2 times the estimated value">the
80% confidence interval on the precision estimate typically spans
0.9-1.2 times the estimated value</a>.

### Trademarks

The following terms are trademarks of Boniface LLC. They are free to use
so long as their use complies with the Nomenclature and Protocol
outlined here.

- Ballistic Precision Classification™
- Ballistic Precision Class™
- BPC™

The trademarks are claimed solely for the purpose of maintaining the
integrity of the system and avoiding market confusion.

## Theory

### Statistical Model

BPC™ assumes that the impact of ballistic shots on a target are normally
distributed with the same variance along any axis. (Empirical data
validate this assumption, and it should be true as long as atmospheric
effects are negligible.[^2]) Therefore, <a
href="Closed_Form_Precision#Symmetric_Bivariate_Normal_Shots_Imply_Rayleigh_Distributed_Distances"
class="wikilink"
title="we use the Rayleigh distribution to model the radius r">we use
the Rayleigh distribution to model the radius r</a>, or dispersion of
each shot, from the center of impact. When the coordinates of the shots
have independent $`N(0,\sigma)`$ distributions along orthogonal axes,
the radius of each shot is described by the Rayleigh probability density
function:

  
  $`f(r,\sigma)=\frac{r}{\sigma^2}e^{−r^2/2\sigma^2}`$

The <a href="Closed_Form_Precision#Rayleigh_Estimates" class="wikilink"
title="unbiased estimator for the parameter σ">unbiased estimator for
the parameter σ</a> comes from
$`\widehat{\sigma^2} = \frac{\sum r_i^2}{2(n−1)}`$, with confidence
$`\widehat{\sigma^2} \sim \frac{\sum r^2}{\chi_{2n-2}^2}`$.

### Simulation

Monte Carlo simulation is adequate for studying and characterizing
precision. In fact, many of the results associated with BPC, like the
distribution of the extreme spread of a particular number of shots, can
only be produced through simulation.

For simulation purposes random shots should be generated as (x, y)
coordinates, where $`X,Y \sim N(0,\sigma)`$. It is critical to "forget"
the known center when using simulated data. When shooting a real gun we
never get to know the true center of impact, and instead have to use the
sample center. Likewise, Monte Carlo simulations must not reference the
known 0 center, and should instead only reference the sample center of
whatever group size is being studied.

## Protocol

The Ballistic Precision Classification™ shall be the upper bound of the
90% confidence range on estimated sigma, in units of MOA, multiplied by
10 and rounded to the nearest integer. For example, if the 90%
confidence value for sigma on a tested gun is 0.47MOA, then the BPC
value is 10 ✕ 0.47 = 4.7, rounded = 5. I.e., in this example we are
saying with 90% confidence that the tested gun’s accuracy is no worse
than Class 5.

### Classifying a Specimen

It is not realistic to assign a BPC with fewer than 10 shots. The 90%
confidence range with just 10 shots will typically extend to 1.4 times
the estimated accuracy value. It will typically take 20 shots to get the
outside bound of the 90% confidence interval to within 20% of the
estimated value.[^3]

You must not discard data points during testing except for an unrelated
failure. (E.g., if you are testing a barrel and you encounter a squib
load, that shot may be excluded. But
"<a href="fliers" class="wikilink" title="fliers">fliers</a>" should not
generally be excluded.)

**Data:** Target distance, and (*x,y*) coordinates of the center of each
shot impact. All shots with the same point of aim must be grouped, but
multiple groups can be used.

**Calculations:** The formulas to transform these data into a confidence
interval for sigma, and the corresponding BPC, are shown in
<a href="Media:BallisticAccuracyClassification.xlsx" class="wikilink"
title="Media:BallisticAccuracyClassification.xlsx">Media:BallisticAccuracyClassification.xlsx</a>.
Given a sample of *n* shots, over *g* groups, at a distance *d*:

1.  For each measurement, convert to units of MOA. For example, if
    measurements are taken in inches, and the target was shot at a
    distance of *d* yards, then divide each measurement by 0.01047*d*
2.  For each group *g*, calculate the center of the group as
    $`(\bar{x}_{i \in g},\bar{y}_{i \in g})`$
3.  For each shot *i*, find its radius squared relative to the center of
    the group as $`r_i^2=(x_i−\bar{x}_g)^2+(y_i−\bar{y}_g)^2`$
4.  Calculate the upper 90% confidence value for sigma as
    `σ`<sub>`U`</sub>`=SQRT[SUM(r2)/CHIINV(0.95,2n-2g)]`
5.  Calculate the Ballistic Precision Class as
    `=ROUND(10 × σ`<sub>`U`</sub>`,0)`

## Notes

<references />

[^1]: The proportion of shots expected to fall within radius *rσ* of the
    center of impact is $`1-e^{-r^2/2}`$.

[^2]: There are two atmospheric effects that can finally create excess
    variance in one axis: Variable wind will increase horizontal
    variance. This is a function of the wind speed and the projectile's
    time-of-flight to the target. Also, as time-of-flight increases,
    variations in muzzle velocity will appear as excess vertical
    variance. Since both of these effects depend on time-of-flight, they
    are typically negligible for high-velocity rifles before 100 yards,
    or for subsonic projectiles before 25 yards.

[^3]: The U.S. Army Marksmanship Unit (AMU) has long used a minimum of 3
    consecutive 10-shot groups fired from a machine rest to test the
    accuracy of service rifles.
