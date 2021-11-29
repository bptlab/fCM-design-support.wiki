## O1 - Model one Object Lifecycle per Data Object.

**Description.**
The designer should use an Object Lifecycle (OLC) consisting of at least one state represented by a circle. Per data object there should exist only one OLC representing all possible state transitions a data object can go through. The designer should model used state transitions in the OLC in fragments. However, this is not necessary.

**Example.**

**Motivation.**

**References.**
[[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O2 - Model the Object Lifecyle of the Case Class.

**Description.**
If applicable, the designer should use state transitions of the case class to indicate important steps/milestones during a case execution.

**Example.**

**Motivation.**

**References.**
[[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O3 - Define States for Data Objects.

**Description.**
The designer should define a state if an activity creates a new data object or if it modifies an existing one.

**Example.**

**Motivation.**

**References.**
[[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O4 - Define Meaningful State Labels.

**Description.**
The designer should use meaningful names for each state. State names should be unique within one OLC. Often, short terms in the past participle or non-active verbs are appropriate to use as state labels.

**Example.**

**Motivation.**

**References.**



## O5 - Use State Transitions to Represent an Update on a Data Object.

**Description.**
The designer should use black arrows (straight lines and loops) to represent a state transition. Start and end states are implicitly given by the fragments, so the designer does not need to mark them specifically.

**Example.**

**Motivation.**

**References.**



## O6 - Affiliation of OLC to Data Class.

**Description.**
The designer should distinctly identify which Data Class an OLC corresponds to.

**Example.**

**Motivation.**

**References.**




# References
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.