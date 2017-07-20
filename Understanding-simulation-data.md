## Randomised chattiness

Version 4 of the model allows for randomising the "chattiness" of _individual_ members of the simulated community.  The model still allows us to choose a global chattiness level. This is modelled in the `initialize-member`procedure:

```` logo
ifelse randomised-chattiness [
      let getrandomchattiness random-normal 0 1
      if getrandomchattiness > 0.5 [set chatty? True ]
      set my-chattiness 1 / (1 + exp (- chattiness - getrandomchattiness ))
      ]
````

`my-chattiness` is the probability that the member will be active at each period if she has not received any comment. The logistic function is there to make sure that it is always constrained between zero and one. 

The nonlinearity of the logistic implies that the mean of the logistic of the sum of a constant plus a normal of mean zero is _greater_ than the logistic of the constant alone. So, all other things being equal, a run of the model with `randomised-chattiness == true` results in a community whose average chattiness is higher than one where `randomised-chattiness == false`

The `chatty?` variable is only there for visual inspection when debugging the model, but it is not used in the estimation.

## Capacity constraint

This is handled in the `do-engagement` routine. It relies on the `max-n-of` NetLogo primitive. When the constraint is allocated according to the rule of prioritising the most active users, the instruction is:

    [...] ask max-n-of capacity latest-tick-active [ my-comments ] [...]
    
where `capacity` refers to the maximum number of comments that the community manager can use in one period; `latest-tick-active` refers to the agentset of members that have posted a comment in the previous period; and `my-comments` is the `members-own` variable over which the primitive works. When the constraint is allocated according to the rule of prioritising the newest users, `my-comments` is replaced by `join-date`.