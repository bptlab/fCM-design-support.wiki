## D1 - Use a Subset of UML Class Diagrams to Model the Data Model.

**Description:**
For representing data models, the designer should use a subset of UML Class Diagrams. Supported notation elements are: Classes with names and (typed) attributes, associations with multiplicities between them.
In addition, goal multiplicity constraints may be defined using a diamond symbol as introduced in [[Haarmann et al., 2021]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references).

**Example:**
![Example_D1](https://github.com/bptlab/fCM-design-support/wiki/examples/D1.png)

**References:**
[[Haarmann et al., 2021]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)


## D2 - Specify a Case Class.

**Description:**
The designer should specify a case class in every fCM data model. The case class does not necessarily contain much information and may be an abstract class, however, it is the class that all the other classes are connected to.

**Example:**
![Example_D2](https://github.com/bptlab/fCM-design-support/wiki/examples/D2.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references), [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)


## D3 - Connect the Case Class to Every Other Class.

**Description:**
The designer should directly or indirectly connect every class in the data model to the case class via existential associations. 

**Motivation:**
When every class in the data model is directly or indirectly connected to the case class via existential associations, each created data object can always be assigned to exactly one case object.

**Example:**
Defendant is the case class, each multiplicity besides it has to be at least 1 which is true in this case. This means that the association between Defendant and, for example, Sentence reduction is *existential*.
![Example_D3](https://github.com/bptlab/fCM-design-support/wiki/examples/D3.png)

**References:**
[[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)



## D4 - Define Multiplicities for Associations.

**Description:**
The designer should define multiplicities on each association in the data model. They should be as specific/narrow as possible. At least one of the two multiplicities per association should have a positive lower bound to ensure a correct data model.
In addition, the designer can add goal multiplicities, indicating how many data objects of each class have to be associated with each other in order to represent a valid final state.

**Example:**
![Example_D4](https://github.com/bptlab/fCM-design-support/wiki/examples/D4.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references), [[Haarmann and Weske, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references), [[Snoeck et al., 2003]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)



## D5 - Use States instead of Attributes for Important Data Changes.

**Description:** Important and essential information for the process should be encoded in data object states. However, the designer can use attributes if required. For instance, attributes must be used for continuous values.

**Motivation:** Fragment-based Case Management is highly data-driven. Therefore, important changes in data should be visible to designers and knowledge workers as states. Attributes can be used for automated decisions and to provide context information to the knowledge worker. Their use depends on the specific needs, tasks and context of the process model.

**Example:** Consider the optional treatment defined in the sentence. If the judge orders a treatment, it is an important step in the process when it is completed. The exact treatment (psychological, physiological, etc.) is instance-specific and should not be defined generally in a state. Therefore it is specified here as an attribute. The state that is reached as soon as the treatment has been completed is assigned to the case class in order to emphasize its importance (cf. [O2](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)#o2---use-the-object-lifecyle-of-the-case-class-to-emphasize-milestones)).

![Example_D5](https://github.com/bptlab/fCM-design-support/wiki/examples/D5.png)

## D6 - Use Consistent Multiplicities.

**Description:** Multiplicity constraints should not contradict themselves. 

**Example:** If a data class is linked to itself via several (indirect) connections in a "circle", the designer should apply the following rule for multiplicities along this "circle": Since each data class A of the "circle" has at least two connections to the other data classes of the "circle", no lower bound of A should be greater than any other upper bound of A.

![Example_D6](https://github.com/bptlab/fCM-design-support/wiki/examples/D6.png)

**References:** [[Haarmann and Weske, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)

## D7 - Mind Cyclic Dependencies.

**Description:** When there is a circle in the data model, the designer should be careful in defining the multiplicities. Beside taking guideline D6 into account, the designer should avoid infinitely cyclic dependencies as defined in [[Montali and Calvanese, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references).

**References:** [[Montali and Calvanese, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#references)

# References
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. target, 1, 1.  
[[Haarmann and Weske, 2020]](https://www.researchgate.net/profile/Stephan-Haarmann/publication/348567787_Data_Object_Cardinalities_in_Flexible_Business_Processes/links/60096b30a6fdccdcb86c3751/Data-Object-Cardinalities-in-Flexible-Business-Processes.pdf) Haarmann, S., & Weske, M. (2020, September). Data Object Cardinalities in Flexible Business Processes. In *International Conference on Business Process Management* (pp. 380-391). Springer, Cham.  
[[Haarmann et al., 2021]](https://link.springer.com/content/pdf/10.1007%2F978-3-030-79382-1_18.pdf) Haarmann, S., Montali, M., & Weske, M. (2021, June). Refining Case Models Using Cardinality Constraints. In *International Conference on Advanced Information Systems Engineering* (pp. 296-310). Springer, Cham.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In *International Conference on Business Process Management* (pp. 38-54). Springer, Cham.  
[[Montali and Calvanese, 2016]](https://s3.eu-central-1.amazonaws.com/eu-st01.ext.exlibrisgroup.com/39UBZ_INST/storage/alma/11/8C/C3/CF/60/E4/41/23/DC/1C/F0/8F/D6/A7/12/E7/preprint-mont-calv-STTT-2016.pdf?response-content-type=application%2Fpdf&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20220110T135651Z&X-Amz-SignedHeaders=host&X-Amz-Expires=119&X-Amz-Credential=AKIAJN6NPMNGJALPPWAQ%2F20220110%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Signature=48a7dd7675f4ec65e26b75eae3a0542621778dbe394c3400854f918048c47ca2) Montali, M., & Calvanese, D. (2016). Soundness of data-aware, case-centric processes. *International Journal on Software Tools for Technology Transfer*, 18(5), 535-558.  
[[Snoeck et al., 2003]](ftp://nozdr.ru/biblio/kolxoz/Cs/CsLn/C/Conceptual%20Modeling%20for%20Novel%20Application%20Domains,%20ER%202003%20Workshops%20ECOMO(LNCS2814,%20Springer,%202003)(ISBN%203540202579)(416s)_CsLn_.pdf#page=116) Snoeck, M., Michiels, C., & Dedene, G. (2003, October). Consistency by construction: the case of MERODE. *In International Conference on Conceptual Modeling* (pp. 105-117). Springer, Berlin, Heidelberg.