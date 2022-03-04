Fragments represent sub-processes (cf. [F2](https://github.com/bptlab/fCM-design-support/wiki/Fragments#f2---use-a-subset-of-bpmn-to-model-fragments)) that are modeled with BPMN elements (cf. [F1](https://github.com/bptlab/fCM-design-support/wiki/Fragments#f1---use-fragments-to-represent-a-structured-part-of-the-process)). Therefore, some guidelines from [Corradini et al.](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references) are used here, since they also apply to the modeling of fragments. They are marked by the reference [Corradini et al. 2018].

## <a name="f1"></a>F1 - Use a subset of BPMN to model fragments.
**Description:** In fragments, the designer should use the following subset of BPMN elements: activities (including types), start and intermediate events (including types), data objects, control flow, XOR gateways, and annotations. For further information on these elements please refer to the [BPMN standard documentation](https://www.omg.org/spec/BPMN/2.0/PDF).


**References:** [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references) 

## <a name="f2"></a>F2 - Use fragments to represent a structured part of the process.
**Description:**
The designer should use a fragment to represent a structured part of a process. A structured part of a process is indicated by a set of activities with low variability in execution. The process should be split up whenever a decision requires human involvement to determine the further execution path. When a fragment is started, the intention should be to execute it till the end, even though in some cases the case may terminate before.

**Motivation:** With too many small fragments, the decision space becomes very complex which makes grasping possible execution paths very difficult.

**Example:**
Consider following example showing two fragments from the introduced [use case](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice).
The different fragments give an impression of how fragments can be modeled in general.
The left fragment consists of two activities that are connected with a control flow. This means that the activity *Conduct court session* is always followed by the activity *Pass sentence*. This behavior is quite typical for semi-structured processes, i.e., that a set of activities is executed in a certain order.
In comparison, the right fragment consists of a single activity. This expresses the fact that the *Appeal* activity is optional and can be selected and executed flexibly at runtime. It therefore also represents a part of the process.

![Example_F2](https://github.com/bptlab/fCM-design-support/wiki/examples/F1.png)

**References:** [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references) 

## <a name="f3"></a>F3 - Use at least one activity for a fragment.
**Description:** A minimal fragment consists of at least one task. Often, the designer should include data objects for pre-conditions to enable the activity correctly (cf. [F4](https://github.com/bptlab/fCM-design-support/wiki/Fragments#f4---use-data-objects-to-model-pre--and-postconditions)).

**Motivation:** Fragments exist to give the knowledge worker the opportunity to select the next activities to be executed. If there are no activities in a fragment, the fragment should not be modeled as such.

**Example:**
Consider following example of a fragment of the [criminal justice use case](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice) consisting of one activity and data conditions. The activity *Imprison defendant* is enabled if its pre-condition (data object *Defendant* in state *[sentenced to imprisonment]*) is met. Executing the activity results in a state transition for the data object *Defendant* from state *[sentenced to imprisonment]* to *[imprisoned]*.

![Example_F3](https://github.com/bptlab/fCM-design-support/wiki/examples/F3.png)

## <a name="f4"></a>F4 - Use data objects to model pre- and postconditions.
**Description:** Whenever possible (and known), the designer should add data pre- and postconditions to activities via data objects and states. There is no separate data precondition for a fragment. It is implicitly given by the precondition of its first activity.

**Motivation:** It is not required to model data conditions since a minimal fragment can consists of only one activity (cf. F3). Nevertheless, it supports process execution in terms of optionality and readability. An activity without any conditions can always be executed but does not add any knowledge/read any data.

**Example:**
Pre- and post-conditions allow to differentiate between control flow enablement and data flow enablement. Consider following example showing two fragments of the [criminal justice use case](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice). The fragment on the left hand-side do have pre- and post-conditions whereas the fragment on the right hand-side do not have conditions.
This means that the right fragment is always data flow enables since the data pre-condition is always met (because there is none). If knowledge workers select this fragment, it directly becomes control flow enabled and the activity *Imprison defendant* can be executed.
In contrast, the left fragment is only data flow enabled if and only if the pre-condition (*Defendant* in state *[sentenced to imprisonment]*) is met. If, for example, the data object *Defendant* is in another state and knowledge workers select this fragment it would only be control flow enabled but not data flow enabled.

We recommend to always use pre- and post conditions if possible to allow the differentiation between these two enablements. 

![Example_F4](https://github.com/bptlab/fCM-design-support/wiki/examples/F4.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann et al., 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## <a name="f5"></a>F5 - Use input and output sets for multiple ingoing and outgoing data objects.
**Description:** If no explicit in- or output sets are provided, pre- and postconditions consisting of multiple data objects require/produce all of the data objects, representing a logical AND. If this is not the desired behavior, the designer should explicitly define in- and output sets. Input and output sets are determined, for example, by different shapes as indicators (see example below).

In addition to BPMN, the following labeling of data objects is allowed:
* "Data Class [state1 | state2]" to indicate that both states are possible for that data object (in respective in- and output sets).
* Similarly, "Data Class [*]" indicates that all states are possible.

**Example:**
Consider following execution example of input/output sets of the [criminal justice use case](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice). We now want to execute the activity *Pass sentence*. So let's have a look at its pre-conditions consisting of multiple data objects. We can differentiate into two input sets shown on the top left and on the bottom left meaning that the activity *Pass sentence* can be executed either if the data object *Defendant* is in state *[in hearing]* AND the *Personal judgement* is in state *[announced]* (marked in blue, top left) or if the data object *Defendant* is in state *[in hearing]* AND the *Personal judgement* is in state *announced* AND the *Sentence* is in state *[appealed]* (marked in red, bottom left).

Let's have a look at the post-conditions of the activity *Pass sentence* shown on the right. In both cases the data object *Sentence* is transitioned to state *[announced]*. The data object *Defendant*, however, can be either transitioned into state *[innocent]* (marked in blue, top right) or into state *[sentenced to imprisonment]* (marked in red, bottom right).
These two options are not marked as an output set since both state transitions are always executed. The alternative of *Defendant* is defined via an OR as explained above.
 
![Example_F5](https://github.com/bptlab/fCM-design-support/wiki/examples/F5.png)

**References:** [[Haarmann et al., 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## <a name="f6"></a>F6 - Use start events only in initial fragments.
**Description:** The designer should use start events to indicate the initial fragments of the process. Only initial fragments can be executed right after case instantiation. They create the [case class data object](https://github.com/bptlab/fCM-design-support/wiki/Data-Model#d2---specify-a-case-class). Thus, they can only be executed once within the same case. Nevertheless, multiple fragments can iclude start events.

**Motivation:** Originally, start events were used for each fragment [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references). However, they do not add any semantics to the process model because a fragment is enabled if the data preconditions are fulfilled.

**Example:**
Consider following example of the [criminal justice use case](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice) showing the start fragment of the process. The fragment is the very beginning of each process execution and therefore contains a start event. 

![Example_F6](https://github.com/bptlab/fCM-design-support/wiki/examples/F6.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## <a name="f7"></a>F7 - Do not use end events.
**Description:** The designer should not use BPMN end events in fragments. The process termination is defined through the goal state.

**Motivation:** Although fCM originally had included end events for each fragment [Hewelt and Weske, 2016], they are not used in the current version. 
The process is terminated only because of data objects that are in special states and not because of completed fragments. Therefore, designers should not use end events since they could imply a wrong understanding. 

**Example:** Consider the case when the activity *Finish sentence* has been completed and the data object *Sentence* is in the state *[served]*. However, the defendant dies before he is released. 
The knowledge worker now selects the lower fragment (Determine death), which is enabled and starts it. After execution of the activity *Determine death* the data object *Defendant* is in the state *[dead]* and the data object *Death certificate* is in the state *[created]*. This combination fulfills the Goal State and the process can thus terminate although the upper fragment is not completely executed. However, when a fragment is started, the intention should be to execute it till the end, even though in some cases the case may terminate before.

![Example_F7](https://github.com/bptlab/fCM-design-support/wiki/examples/F7.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## <a name="f8"></a>F8 - Use gateways or multiple fragments to model (automated) decisions.
**Description:** The designer should use XOR gateways to represent _automated decisions_ since knowledge workers do not necessarily have to get involved. For every decision that requires intervention of knowledge workers, the designer should model additional fragments instead of an XOR gateway.

**Motivation:** Syntactically, fCM always allows decisions to be modeled using XOR gateways or additional fragments. According to the Semiotic Clarity principle presented in [Moody, 2009], there should be a 1:1 correspondence between semantic constructs and notations to facilitate mental mapping. Therefore, these two notations should be used to clearly distinguish automated and manual decisions in a process.

**Example:**
Consider following example of the [criminal justice use case](https://github.com/bptlab/fCM-design-support/wiki/Example-Use-Case---Criminal-Justice). We want to take a look at the different types of decisions taking place during process execution. Three activities (The mandatory activities *Finish sentence* and *Release defendant*, and the optional activity *Conduct Treatment*) are modeled in two different ways. On the top they are modeled as a subprocess in one single fragment whereas at the bottom they are modeled via three fragments. 
In the upper fragment the decision whether a treatment has to be conducted is modeled as an automated decision since the fragment includes the XOR gateway.
The three fragments on the bottom model the same decision as a decision taken by knowledge workers since they actively have to select the fragment containing the activity *Conduct treatment* to enable the control flow.

![Example_F8](https://github.com/bptlab/fCM-design-support/wiki/examples/F8.png)

**References:** [[Moody, 2009]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## <a name="f9"></a>F9 - Do not use gateways at the beginning of a fragment.
Description: The designer should not use a gateway at the beginning of a fragment.

Motivation: During execution, the knowledge worker would have to manually start a gateway instead of an activity. This would have questionable semantics.

## <a name="f10"></a>F10 - Limit the use of text annotations.
**Description:** The designer should limit the use of annotations to reduce complexity and overwhelming when reading the model.

**References:** [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)


## <a name="f11"></a>F11 - Label notation elements.
**Description:** The designer should label activities with a combination of one verb (present tense) and one object. Data objects should be labeled via a qualified noun and a state in squared brackets. States should be labeled using past participles or non-active verbs.
In general, the designer should try to use short, simple and unique keywords for labeling.

**Example:**
![Example_F11](https://github.com/bptlab/fCM-design-support/wiki/examples/F11.png)

**References:** [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## <a name="f12"></a>F12 - Distinguish between control flow and data flow.
**Description:** The designer can use multiple dotted arrows per activity for ingoing/outgoing data flow but only one black arrow to model ingoing/outgoing sequence flow.

**Example:**
![Example_F12](https://github.com/bptlab/fCM-design-support/wiki/examples/F12.png)

**References:** [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)



# References
[[Corradini et al., 2018]](https://openportal.isti.cnr.it/data/2018/382375/2018_382375.postprint.pdf) Corradini, F., Ferrari, A., Fornari, F., Gnesi, S., Polini, A., Re, B., & Spagnolo, G. O. (2018). A guidelines framework for understandable  BPMN models. Data & Knowledge Engineering, 113, 129-154.  
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. *Central-European Workshop on Services and their Composition (ZEUS 2020)*, 1, 1.  
[[Haarmann et al., 2020]](https://arxiv.org/pdf/2012.02245.pdf) Haarmann, S., Montali, M., & Weske, M. (2020). Technical Report: Refining Case Models Using Cardinality Constraints. arXiv preprint arXiv:2012.02245.  
[[Hewelt and Weske, 2016]](https://www.researchgate.net/publication/307585126_A_Hybrid_Approach_for_Flexible_Case_Modeling_and_Execution) Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In International Conference on Business Process Management (pp. 38-54). Springer, Cham.  
[[Moody, 2009]](https://ieeexplore.ieee.org/abstract/document/5353439) Moody, D. (2009). The “physics” of notations: toward a scientific basis for constructing visual notations in software engineering. IEEE Transactions on software engineering, 35(6), 756-779.