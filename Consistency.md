## C1 - Make the Goal State a Subset of the OLCs.

**Description:**
The designer should assure that all states included in the goal state are also included in the corresponding OLCs.

**Example:**

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)



## C2 - Use Labels of Data Objects Consistently in OLCs and Fragments.

**Description:**
The designer should assure that each data object used in a fragment belongs to an OLC. Each state label used for a data object in a fragment should also be modeled as a state in the corresponding OLC.

**Example:**

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)



## C3 - Use State Transitions of Data Objects Consistently in OLCs and Fragments.

**Description:**
The designer should assure that each fragment is executable, i.e., each state transition in the fragments should correspond to a state transition in the related OLC. This dependency is also called "Object Behavior Conformance".

**Example:**

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)



## C4 - Use Data Classes Consistently in OLC and Data Model.

**Description:**
The designer should model one OLC for every single data class in the data model.

**Example:**

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)



## C5 - Use Data Objects in Fragments Consistently to the Data Classes in the Data Model.

**Description:**
For each data object used in any fragment, the designer should model exactly one class in the data model.  
Whenever the designer creates data objects of dependent classes in the data model, the creating activity either has to have a data object of the dominant class as precondition or as another created data object in the same output set (Contextual Batch Processing).  
For multiplicities in the data model which are greater than 1, the designer has to use List-Dataobjects to model the contextual relation in a fragment (Contextual Object Creation).

**Example:**

**Motivation:**

**References:** [[Haarmann and Weske, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency/#references)




# References
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. *target*, 1, 1.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.  
[[Haarmann and Weske, 2020]](https://www.researchgate.net/profile/Stephan-Haarmann/publication/348567787_Data_Object_Cardinalities_in_Flexible_Business_Processes/links/60096b30a6fdccdcb86c3751/Data-Object-Cardinalities-in-Flexible-Business-Processes.pdf) Haarmann, S., & Weske, M. (2020, September). Data Object Cardinalities in Flexible Business Processes. In International Conference on Business Process Management (pp. 380-391). Springer, Cham.