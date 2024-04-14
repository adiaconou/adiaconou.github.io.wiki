### Signs that a solution to a problem might be too complex...

***

_**The solution is not intuitive or is difficult to reason about**_

Sometimes this is due to poor design, and others it is the nature of the problem. Unintuitive solutions are difficult to implement and test. They are brittle and a challenge to maintain without tribal knowledge. Adding new capabilities in the future is difficult without introducing regressions, and often have to be completely re-written once the tribal knowledge is gone.

***

_**The solution is simple, but increases the complexity of the system in which it is implemented (even just a little bit)**_

These changes are insidious because they quietly introduce entropy. Innocuous changes that are easier to implement than say no to, give quick but inconsequential wins, and add little bits of complexity here and there create death-by-a-thousand-cuts. Avoiding this trap requires a disciplined team.

***

_**High effort-to-value ratio - the effort to implement the solution is disproportionate to the value in solving the problem**_

We may initially perceive there to be a straight forward solution to what seems like an important problem. Once the details are worked out, the solution ends up being more complex and larger in scope than expected. Because we may be anchored to solving the problem, we fail to revisit our assumption that this problem has importance commensurate with the effort to solve it.
 
***

_**The solution cannot be easily tested**_

Things that are difficult to test are difficult to maintain and tend to break a lot relative to the velocity of change in the system. Sometimes it takes just a little more thought or effort to make something testable.

***

_**The solution optimizes for things that don't address specific requirements**_

Don't over-engineer solutions.

***

_**Requirements written without a clear customer use-case (e.g. "The user must be able to do X..." So that?**_

Stakeholders will often say they want X, Y and Z, without describing the customer need. These requirements, if not inspected, will create project bloat. With a little bit of inspection, they can often be eliminated or pushed out to later phases of the project. Challenge every requirement where there isn't an obvious need for the user.

***

If you recognize any of these patterns, it should be a signal to step back and ask yourself (or your team) "Can I/we simplify this?" More often than not the answer should either be "Yes" or "This problem isn't worth solving."
