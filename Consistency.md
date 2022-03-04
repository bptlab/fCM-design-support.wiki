## <a name="c1"></a>C1 - Make the Goal State a Subset of the OLCs.

**Description:**
The designer should assure that all states included in the goal state are also included in the corresponding OLCs.

**Example:**
Consider the [example use case of criminal justice](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice). Each states included in the goal state are also defined in the respective OLCs as shown in the figure below.

![Example_C1](https://github.com/bptlab/fCM-design-support/wiki/examples/C1.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)

## <a name="c2"></a>C2 - Data Classes in the Fragments should match the Data Model

**Description:**
The designer should ensure that the classes of all data objects used in the fragments can be found in the data model.

**Example:**
Each fragment of the [example use case of criminal justice](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice) only uses data objects that are also defined in the data model.

![Example_C2](https://github.com/bptlab/fCM-design-support/wiki/examples/C2.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)

## <a name="c3"></a>C3 - Use State Labels and State Transitions of Data Objects consistently in OLCs and Fragments.

**Description:**
Each state *label* used for data objects in fragments should also be modeled as a state in the corresponding OLC. The OLC can contain more states than shown in the fragments.  
The designer should ensure that each state *transition* in the fragments corresponds to a state transition in the related OLC. This dependency is also called "Object Behavior Conformance".  
The OLC can contain additional state transitions. However, to better ensure consistency between the OLC and the fragments, most state transitions should be included in the fragments. 

**Example:**
The activity *Free defendant* performs a state transition on the data object *Defendant* from state *[innocent]* into state *[free]*. This state transitions is also encoded in the respective OLC.

![Example_C3](https://github.com/bptlab/fCM-design-support/wiki/examples/C3.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)


## <a name="c4"></a>C4 - Use Data Classes Consistently in OLC and Data Model.

**Description:**
The designer should model exactly one OLC for every single data class in the data model. If data classes have the same behavior, the designer can use one OLC for them.

**Example:**
As shown below, each OLC can be mapped to one data class defined in the data model.

![Example_C4](https://github.com/bptlab/fCM-design-support/wiki/examples/C4.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Consistency#references)


## <a name="c5"></a>C5 - Provide Context Data Objects from Data Model on Data Object Creation in Fragments.

**Description:** 
A dependant class is a class which has an existential association, i.e., associations with lower bounds of 1 or greater, to a context class. Whenever the designer creates an activity that creates a data object of the dependent class, the activity also should read or create a data object of the context class (Contextual Object Creation).

**Example:**
Consider the data class *Sentence reduction* defined in the data model of the [example use case of criminal justice](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice). It has existential associations to the classes *Defendant* and *Sentence*. If a data object reference is created, for example by the activity *Request sentence reduction* (see fragment, marked in red), the activity must read both data objects *Sentence* and *Defendant* (marked in blue). 

![Example_C5](https://github.com/bptlab/fCM-design-support/wiki/examples/C5.png)

**References:** [[Haarmann and Weske, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency/#references)


## <a name="c6"></a>C6 - Provide Context Data Objects from Data Model on List Object Reading in Fragments.

**Description:** 
Whenever the designer creates an activity that reads a list data object, the activity should read a data object from a context class (Contextual Batch Processing).

**Example:**
Consider following fragment shown below. The activity *Pass sentence* reads a list data object *Personal Judgement* and therefore also has to read the data object *Defendant* from the context class.

![Example_C6](https://github.com/bptlab/fCM-design-support/wiki/examples/C6.png)

**References:** [[Haarmann and Weske, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency/#references)

## <a name="c7"></a>C7 - Model the Goal State in the Fragments.

**Description:** The designer should include each state of the Goal State, i. e., every part of the disjunctive normal form, in the fragments. 

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Consistency/#references)

# References
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. *Central-European Workshop on Services and their Composition (ZEUS 2020)*, 1, 1.  
[[Haarmann and Weske, 2020]](https://www.researchgate.net/profile/Stephan-Haarmann/publication/348567787_Data_Object_Cardinalities_in_Flexible_Business_Processes/links/60096b30a6fdccdcb86c3751/Data-Object-Cardinalities-in-Flexible-Business-Processes.pdf) Haarmann, S., & Weske, M. (2020, September). Data Object Cardinalities in Flexible Business Processes. In *International Conference on Business Process Management* (pp. 380-391). Springer, Cham.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.  