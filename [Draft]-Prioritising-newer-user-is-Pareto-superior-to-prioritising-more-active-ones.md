In my second estimation, a surprising result appeared. When the community manager is capacity-constrained, an allocation of capacity that prioritises newer users reduces inequalities. This is intuitive in the sense of the Kims. But an allocation that prioritises more active users does *not* increase either membership strength (mobilisation) nor total number of comments (activity). The capacity allocation rule "focus on new members" is Pareto-superior to "focus on the most active members".

Meanwhile, I noticed that the capacity constraint (100 comments per period) was only biting in relatively few cases. When the online community is still small, the community manager can easily engage with everybody who is active. It is only over the 400 members or so (and then only if the global chattiness parameter is high) that the constraint "bites". So, maybe the lax constraint eliminates the tradeoff between activity and inclusivity?

I launched a small scale simulation to explore this. I chose high values for global chattiness and intimacy strength, so as to get newer members to be much less active than older ones. Half of the model runs used the same capacity constraint of 100 comments per period; the other half had a much tighter capacity of 10 comments per period. 

The dummy variable `d_priority_newer` takes value 1 if the allocation rule is "prioritise newer members", 0 if it is the alternative "prioritise more active members".

Results:

* `corr d_priority_newer dropouts = -0.5388` No surprise: prioritising newer members in community management fights the exclusionary action of a high intimacy strength.
* `corr d_priority_newer totalcomments = 0.3961` Surprise. This correlation was expected to be negative. T-tests on the null that `totalcomments | (priority = "newer") = totalcomments | (priority = "more active")` reject the null hypothesis (`N = 16`). 
* The effect disappears when `onboard = "true"`(the correlation remains positive, but now the t-test does not reject the null). When `onboard = "false"` the correlation is `0.644`, and the t-test rejects the null. It seems that the benefits on output of an engagement policy with `priority = "newer"` can also be reaped by choosing the `priority = "more active"` rule for engagement, and adding onboarding on top. 

What is driving this positive effect of `priority = "newer"` on the level of activity? It seems to be the frequency with which the community manager hits the capacity constraint.

    . count if constrained > 0 & priority == "newer"
    0
    . count if constrained > 0 & priority == "more active"
    16

The choice of allocation rule has an indirect influence on the number of comments that the community manager ends up. This is mediated by how much the capacity constraint "bites". 

    H0: totalcomments | (priority = "newer") = totalcomments | (priority = "more active") if capacity == 10
    Reject H0
    H0: totalcomments | (priority = "newer") = totalcomments | (priority = "more active") if capacity == 100
    Do not reject H0

Prioritising newer users seems to "smooths out" the time profile of community activity. In the presence of a tight capacity constraint, this makes for an easier-to-manage community; community managers do not hit the capacity constraint as often, and they are able to contribute more effectively to the community's life. 