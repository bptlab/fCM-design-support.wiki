## D1 - Use a Subset of UML Class Diagrams to Model the Data Model.

**Description.**
For representing Data Models, the designer should use a subset of UML Class Diagrams. Supported notation elements are: Classes with Names and (typed) Attributes, Associations with multiplicities between them.
In addition, goal multiplicity constraints may be defined using a diamond symbol as introduced in [[Haarmann et al., 2021]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references).

**Example.**

**Motivation.**

**References.**
[[Haarmann et al., 2021]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)


## D2 - Specify a Case Class.

**Description.**
The designer should specify a case class in every fCM data model. The case class does not necessarily contain much information and may be an abstract class, however, it is the class that all the other classes are connected to.

**Example.**

**Motivation.**

**References.**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)


## D3 - Connect the Case Class to Every Other Class.

**Description.**
The designer should directly or indirectly connect every class in the data model to the case class via existential associations. Beyond that, the designer may use any number of additional associations between classes.

**Example.**

**Motivation.**
When every class in the data model is directly or indirectly connected to the case class via existential associations, each created data object can always be assigned to exactly one case object.

**References.**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)



## D4 - Define Multiplicities for Associations.

**Description.**
The designer should define multiplicities on each association in the data model. They should be as specific/narrow as possible.
In addition, the designer should add goal multiplicities, indicating how many data objects of each class have to be associated with each other in order to represent a valid final state.

**Example.**

**Motivation.**

**References.**



## D5 - 

**Description.**

**Example.**

**Motivation.**

**References.**



# References
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. target, 1, 1.  
[[Haarmann et al., 2021]](https://link.springer.com/content/pdf/10.1007%2F978-3-030-79382-1_18.pdf) Haarmann, S., Montali, M., & Weske, M. (2021, June). Refining Case Models Using Cardinality Constraints. In *International Conference on Advanced Information Systems Engineering* (pp. 296-310). Springer, Cham.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.