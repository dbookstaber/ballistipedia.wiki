# Extreme Spread

|                                                              |
|--------------------------------------------------------------|
| <img src="media/Bullseye.jpg" title="Bullseye.jpg" width="50"      
 alt="Bullseye.jpg" /> This page is a draft and needs review!  |

# Experimental Summary

<table>
<tbody>
<tr>
<td><p>Given</p></td>
<td><ul>
<li>set of <em>n</em> shots {<span
class="math inline">(<em>h</em><sub>1</sub>, <em>v</em><sub>1</sub>), (<em>h</em><sub>2</sub>, <em>v</em><sub>2</sub>), ..., (<em>h</em><sub><em>n</em></sub>, <em>v</em><sub><em>n</em></sub>)</span>}<br />
</li>
</ul>
<p>All of the (<em>h</em>,<em>v</em>) positions do not need to be known
so a ragged hole will suffice.</p></td>
</tr>
<tr>
<td><p>Assumptions</p></td>
<td><ul>
<li>Ideally the shots would have a circular pattern (i.e. the shots
would have the Rayleigh Distribution).
<ul>
<li><span
class="math inline"><em>h</em> ∼ 𝒩(<em>h̄</em>, <em>σ</em><sub><em>h</em></sub><sup>2</sup>), <em>v</em> ∼ 𝒩(<em>v̄</em>, <em>σ</em><sub><em>v</em></sub><sup>2</sup>)</span></li>
<li>Horizontal and vertical dispersion are independent.</li>
<li><span
class="math inline"><em>σ</em><sub><em>h</em></sub> = <em>σ</em><sub><em>v</em></sub></span>
(realistically <span
class="math inline"><em>σ</em><sub><em>h</em></sub> ≈ <em>σ</em><sub><em>v</em></sub></span>)</li>
<li><span class="math inline"><em>ρ</em> = 0</span></li>
<li><span class="math inline">$PDF_{r_i}(r) =
\frac{r}{\Re^2}e^{-r^2/2\Re^2}$</span></li>
</ul></li>
</ul>
<dl>
<dt></dt>
<dd>
<dl>
<dt></dt>
<dd>
<strong>Note:</strong> It is not necessary to calculate the COI, nor the
constant <span class="math inline">ℜ</span>, to calculate the Extreme
Spread.
</dd>
</dl>
</dd>
</dl>
<ul>
<li>No Fliers</li>
</ul></td>
</tr>
<tr>
<td><p>Data transformation</p></td>
<td><p>Identify two holes, <span
class="math inline"><em>i</em>, <em>j</em></span> which are the farthest
apart and measure <span class="math inline"><em>E</em><em>S</em></span>.
 <span class="math inline">$ES = \sqrt{(x_i - x_j)^2 + (y_i -
y_j)^2}$</span></p></td>
</tr>
<tr>
<td><p>Experimental Measure</p></td>
<td><p><span class="math inline"><em>E</em><em>S</em></span></p></td>
</tr>
</tbody>
</table>

## Given

The requirements for this test are very basic. Just a target with $`n`$
shots, and some measuring device. Assuming an Extreme spread of under 6
inches then a vernier caliper is used. A measurement is possible to a
few thousandths of an inch which is vastly more precision than is
usually required. From longer distance a ruler, or perhaps a tape
measure.

## Assumptions

None are needed to make measurement. However some points are worth
considering.

- The same ES measurement could result from a vertical group to a round
  group. If the shooting process can vary that much then the ES
  measurement won't give any indication of the change.

  
  
If the shot patterns aren't "fairly" round, then using the measurement
makes little sense. For instance if muzzle velocity variations are
severe, then the vertical range will dominate the ES measurement. Muzzle
velocity variations would correlate better with vertical range than with
ES.

- Making assumptions about the dispersion will enable theoretical
  predictions about the ES measurement. It must be realized that the
  theoretical solution, assuming the Rayleigh distribution and using
  Monte Carlo simulation, isn't some arbitrary goal, it is the best case
  scenario.

## Data transformation

The data transformation for a human has simple requirements, just the
ability to locate the holes which are the furthest apart and measure the
distance between them. If the target has a ragged hole it can be a bit
tricky, but the edges of the hole should have enough curvature to make
shot location possible.

If measuring on the range, then the center of the hole is difficult to
locate. Typically a vernier caliper (cheap is fine!) would be used to
measure the distance from the outside edges of the holes, then the
bullet caliber subtracted to get a c-t-c measurement.

  
{\| class="wikitable"

\| <img src="media/Bullseye.jpg" title="Bullseye.jpg" width="50"
alt="Bullseye.jpg" /> A cheap (\$10-\$20) vernier caliper works fine.
There is no need for a \$2,000 one that measures to
1/10,000<sup>th</sup> of an inch and has National Bureau of Standards
calibration. The vernier caliper is nice for the c-t-c measurement
because the knife edges will be parallel and won't obscure the edges of
the bullet hole. Thus it is easy to accurately place both of the knife
edges on a tangent to the curved bullet holes. \|}

If using a computer then the center location would be a matter
programming. For example a mouse might be used simply to point out the
holes, or to drop a dot at the center of the hole, or to drag a circle
over the hole. The computer would then make the c-t-c measurement.

## Experimental Measure

No calculation needs to be done to get the measurement. The single
physical measurement is the data sought for the target.

# See Also

<a href="Projectile_Dispersion_Classifications" class="wikilink"
title="Projectile Dispersion Classifications">Projectile Dispersion
Classifications</a> - A discussion of the different cases for projectile
dispersion
