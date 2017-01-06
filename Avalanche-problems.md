# Common features

**REMOVE THAT SECTION FROM _Concept_**

In order to determine the relevance of each avalanche problem within a grid-cell/point/area we define a scoring system that allows comparing them. We identify the factors that will influence if an AP is present and/or of concern. The factors are divided in _main factors_ and _weighting factors_. Main factors are those that are required for the individual AP (e.g., a new snow problem requires a recent snowfall). Weighting factors are those that contribute to an AP. They can make them more or less severe, but do not influence their existence (e.g., a new snow problem might be less severe if the bonding to the existing snow surface is favorable).
The main factors define the scoring range (0-100 points). Weighting factors only apply a weight within an adequate range (e.g. 0.8-1.0, default 0.9) to the score derived from the main factors.

Each AP has a decay-function that controls the decay of the score over time given that its driving factors are no longer relevant/pronounced.

The adavantage of using a score and decay function is that the previous state of the snowpack is taken into account in a computing-efficient manner. Its down-side is that it is difficult to follow the effect of previous events in detail and refine the scoring system based on simple examples.

# New snow problem

##  Storm slabs

-|-|-
Factors|Main|Weighting
-|-|-
|New snow amount| x | |
|Wind speed | x| |
|Air temperature | | x |
|---|---|---|


We calculate the score for each time step based on the factors value at that given time step. The resulting score will be added or subtracted from the previous score.

Reduction should also depend on the height of the previous score, e.g high values drop faster than low values!?

The new snow problem is very dynamic. It will raise quickly and decay quickly under certain conditions.





### Decay function


