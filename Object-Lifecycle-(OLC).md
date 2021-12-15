## O1 - Model one Object Lifecycle per Data Object.

**Description:**
The designer should use an Object Lifecycle (OLC) consisting of at least one state represented by a circle. Per data object there should exist only one OLC representing all possible state transitions a data object can go through. The designer should model used state transitions in the OLC in fragments. However, this is not necessary.

**Example:**
![Example_O1](https://github.com/bptlab/fCM-design-support/wiki/examples/O1.png)

**Motivation:**
The OLC is closely related to the data objects in the fragments. However, the OLC cannot be changed at run-time. Therefore, it should contain all possible transitions of the use case. The OLC can also contain additional state transitions. To better ensure consistency between the OLC and the fragments, this guideline recommends to reflect as many of the status transitions from the OLC also in the fragments.

**References:**
[[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O2 - Model the Object Lifecyle of the Case Class.

**Description:**
If applicable, the designer should use state transitions of the case class to indicate important steps/milestones during a case execution.

**Example:**
![Example_O2](https://github.com/bptlab/fCM-design-support/wiki/examples/O2.png)

**References:**
[[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O3 - Define States for Data Objects.

**Description:**
The designer should define a state if an activity creates a new data object or if it modifies an existing one.

**Example:**
![Example_O3](https://github.com/bptlab/fCM-design-support/wiki/examples/O3.png)

**References:**
[[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O4 - Define Meaningful State Labels.

**Description:**
The designer should use meaningful names for each state. State names should be unique within one OLC. Often, short terms in the past participle or non-active verbs are appropriate to use as state labels.

**Example:**
![Example_O4](https://github.com/bptlab/fCM-design-support/wiki/examples/O4.png)

**References:**
[[Avila et al., 2020]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references), [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)



## O5 - Use State Transitions to Represent an Update on a Data Object.

**Description:**
The designer should use black arrows (straight lines and loops) to represent a state transition. Start and end states are implicitly given by the fragments, so the designer does not need to mark them specifically.

**Example:**
![Example_O5](https://github.com/bptlab/fCM-design-support/wiki/examples/O5.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)


## O6 - Affiliation of OLC to Data Class.

**Description:**
The designer should distinctly identify which Data Class an OLC corresponds to.

**Example:**
![Example_O6](https://github.com/bptlab/fCM-design-support/wiki/examples/O6.png)

**Motivation:**
An OLC always belongs to a certain data class. This connection can be made clear, for example, by headings or annotations above the OLC. Since no concrete notation exists, the modeler can decide how to clarify the affiliation of the OLC to the data object.

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#references)



# References
[[Avila et al., 2020]](https://www.emerald.com/insight/content/doi/10.1108/BPMJ-10-2019-0407/full/html)Avila, D. T., dos Santos, R. I., Mendling, J., & Thom, L. H. (2020). A systematic literature review of process modeling guidelines and their empirical support. *Business Process Management Journal.*  
[[Corradini et al., 2018]](https://www.sciencedirect.com/science/article/pii/S0169023X1630341X?casa_token=vYcQO-A5nPkAAAAA:soTgOefroCga4ulAxCH_t4j1C3aSnUP1PPFs1722WyAzP2mQx9e2BeZSUpYAqTmOSTMNO27Zz8o)Corradini, F., Ferrari, A., Fornari, F., Gnesi, S., Polini, A., Re, B., & Spagnolo, G. O. (2018). A guidelines framework for understandable BPMN models. *Data & Knowledge Engineering*, 113, 129-154.  
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. *target*, 1, 1.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.