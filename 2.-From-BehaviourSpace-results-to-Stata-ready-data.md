NetLogo does not provide a simple way to compute the in-run standard error of Gini coefficients, while Stata does. This means moving the computation of the Gini coefficients downstream in the workflow. To do that, I have to save the `ms` (membership strength) and the `nc` (number of comments) of each member in the Behaviour Space result file. I also have to save `id` to keep track of the identity of each member.

Behaviour Space saves these as lists. 

        "map idlist sort members": "[1 2 3 4 5 6 ... ]"
        "map mslist sort members": "[45.724154126982995 46.608309665602285 44.543471462796475 ... ]"
        "map nclist sort members": ""[212 210 228 206 209 ... ]"

Notice that the `id`s are integers in progressive order; the `ms`s are floats, because membership strength decays over time; and `nc`s are integers, but in no particular order. The numbers above are taken from [my second experiment's output file](https://github.com/albertocottica/community-management-simulator/blob/master/Data/Online_communities_v4%20intimacy-strength%20vs.%20policies%20vs.%20priority%20vs.%20randomised-chattiness-table.csv). 

The output file of Behaviour Space has one row per run of the model. Within each row, agent-specific values are saved as lists.

Next, I run [this Python](https://github.com/albertocottica/community-management-simulator/blob/master/Code%20to%20apply%20on%20BS%20output/Python/convert_BS_file_4_Stata.py) script to "flatten" the data structure. It reads the Behaviour Space out put file and produces a file that has one row _per agent_ (online community members are the agents of this model). [This](https://github.com/albertocottica/community-management-simulator/blob/master/Data/dataByTurtle_v4_replica.csv) is a large file with `700 * num_of_runs` rows (1.2 million). Each run is represented by 700 rows. All non-agent specific values are of course identical within the rows of the same run; only the three agent-specific variables described above vary across all rows.
