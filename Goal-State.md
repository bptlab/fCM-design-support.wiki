## GS1 - Use a Disjunctive Normal Form to Model Goal States.

**Description:**
The designer should model the goal state as disjunctive normal form of data objects in object lifecycle states. The goal state indicates when a case instance may be terminated.  
Data objects in lifecycle states can be denoted as "(Classname[StateA|StateB|...])" with the semantic of "all instances of class 'Classname' are in state 'StateA' or state 'StateB' or ...". This notation is explicitely supported, as "(Classname[StateA]) ∨ (Classname[StateB]) ∨ ..." has the semantic of "All instances of class 'Classname' are in state 'StateA' or all instances of class 'Classname' are in state 'StateB' ...".

**Example:**
![Example_GS1](https://github.com/bptlab/fCM-design-support/wiki/examples/GS1.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Goal-State#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Goal-State#references)  
Note: In the literature, goal states are also referred to as goal specifications or termination conditions.

## GS2 - Include all Relevant Data Objects in the Goal State.

**Description:** For the Goal State, it is recommended that all important data object states are specified in order to emphasize contextual interdependencies. This means that the designer should also include those data object states that are implicitly given by other data object states.

**Example:**
![Example_GS2](https://github.com/bptlab/fCM-design-support/wiki/examples/GS2.png)

# References
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. *Central-European Workshop on Services and their Composition (ZEUS 2020)*, 1, 1.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.