### Signs that a solution to a problem might be too complex...

***

_**The solution is not intuitive or is difficult to reason about**_

These types of solutions tend to be prone to mistakes when it comes time to implement. They are also brittle and difficult to maintain without tribal or deep domain knowledge, with future updates being difficult to make safely.

***

_**The solution is simple, but increases the complexity of the system in which it is implemented (even just a little bit)**_

These are some of the most insidious changes because they quietly introduce entropy into systems. Seemingly innocuous changes that are easy to implement, give quick (often inconsequential) wins, but add little bits of complexity here and there that lead to death-by-a-thousand-cuts of otherwise well architected systems. It takes a great deal of awareness and discipline within a team to avoid this trap.

***

_**High effort-to-value ratio - the effort to implement the solution is disproportionate to the value in solving the problem**_

In many cases, we initially perceive there to be a straight forward solution to what, at the time, seems like an important problem. Once we iron out the details, the solution turns out to be more complex and larger in scope than we expected, but we've already anchored ourselves on solving the problem. The opportunity cost can be very high if we don't revisit our assumptions of the importance of the problem, or we don't have a good understanding of the impact of solving the problem.
 
***

_**The solution cannot be easily tested**_

Things that are difficult to test are difficult to maintain and tend to break a lot relative to the velocity of change in the system. Sometimes it takes just a little more thought or effort to make something easily testable.

***

_**The solution optimizes for things that don't address specific requirements**_

Don't over-engineer solutions.

***

_**Requirements written without a clear customer use-case (e.g. "The user must be able to do X..." So that?**_

Stakeholders will often say they want X, Y and Z, without a clear or easy to intuit customer need. These types of requirements tend to bloat the scope of projects, and with a little bit of inspection, can be eliminated or pushed out. Challenge every requirement where there isn't an obvious need for the user. In some cases, stakeholders may pass along what users want, which is not always what they need or what we should build for them. It's nice to build features users want, but we have to make sure we build what they need first.

***

If you recognize any of these patterns, it should be a signal to step back and ask yourself (or your team) "Can I/we simplify this?" More often than not the answer should either be "Yes" or "This problem isn't worth solving."
