NetLogo does not provide a simple way to compute the in-run standard error of Gini coefficients, while Stata does. This means moving the computation of the Gini coefficients downstream in the workflow. To do that, I have to save the `ms` (membership strength) and the `nc` (number of comments) of each member in the Behaviour Space result file. I also have to save `id` to keep track of the identity of each member.

Behaviour Space saves these as lists. 

        "map idlist sort members": "[1 2 3 4 5 6 ... ]"
        "map mslist sort members": "[45.724154126982995 46.608309665602285 44.543471462796475 ... ]"
        "map nclist sort members": ""[212 210 228 206 209 ... ]"

Notice that the `id`s are integers in progressive order; the `ms`s are floats, because membership strength decays over time; and `nc`s are integers, but in no particular order. The numbers above are taken from [my second experiment's output file](https://github.com/albertocottica/community-management-simulator/blob/master/Data/Online_communities_v4%20intimacy-strength%20vs.%20policies%20vs.%20priority%20vs.%20randomised-chattiness-table.csv). 
