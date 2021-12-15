Fragments represent sub-processes (cf. [F1](https://github.com/bptlab/fCM-design-support/wiki/Fragments#f1---use-fragments-to-represent-a-structured-part-of-the-process)) that are modeled with BPMN elements (cf. [F2](https://github.com/bptlab/fCM-design-support/wiki/Fragments#f2---use-a-subset-of-bpmn-to-model-fragments)). Therefore, some guidelines from [Corradini et al.](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references) are used here, since they also apply to the modeling of fragments. They are marked by the reference [Corradini et al. 2018].

## F1 - Use fragments to represent a structured part of the process.
**Description:**
The designer should use a fragment to represent a structured part of a process consisting of activities that are always executed in the same order (or are part of a concurrent execution pattern) without any of them being optional.

**Example:**
![Example_F1](https://github.com/bptlab/fCM-design-support/wiki/examples/F1.png)

**References:** [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references) 

## F2 - Use a subset of BPMN to model fragments.
**Descriptions:** In fragments, the designer should use the following subset of BPMN elements: activities (including types), start and intermediate events (including types), data objects, control flow, XOR gateway, and annotations. 

**Example:**
![Example_F2](https://github.com/bptlab/fCM-design-support/wiki/examples/F2.png)

**References:** [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references) 

## F3 - Use at least one activity for a fragment.
**Description:** A minimal fragment consists of at least one task. Often, the designer should include data objects for pre-conditions to enable the activity correctly (cf. [F4](https://github.com/bptlab/fCM-design-support/wiki/Fragments#f4---use-data-objects-to-model-pre--and-postconditions)).

**Example:**
![Example_F3](https://github.com/bptlab/fCM-design-support/wiki/examples/F3.png)

## F4 - Use data objects to model pre- and postconditions.
**Description:** Whenever possible (and known), the designer should add data pre- and postconditions to activities via data objects and states. There is no separate data precondition for a fragment. It is implicitly given by the precondition of its first activity.

**Motivation:** It is not necessary to model data conditions since a minimal fragment can consists of only one activity (cf. F3). Nevertheless, it supports process execution in terms of optionality and readability. An activity without any conditions can always be executed but does not add any knowledge/read any data.

**Example:**
![Example_F4](https://github.com/bptlab/fCM-design-support/wiki/examples/F4.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann et al., 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F5 - Deal with multiple data objects for one activity.
**Description:** Depending on the process' context, the designer should choose one out of three options to model the enablement of activities:
* Logical AND: The designer should use a logical AND if an activity is only enabled when multiple data objects are in a specific state. In this case, the designer should link all data objects to the activity via a dotted arrow.
* Exclusive OR with (multiple sets of) different data objects: When different logical ANDs enable an activity, the designer should define (an) Input/Output set(s).
* Same data object but different states: If the input condition of an activity consists of only one exclusive or of the same data object, the designer should note the data objects once and define a logical expression in the state brackets as following:
    * All states are allowed: [*]
    * One state out of a set of states is allowed: [state1 | state2]

The designer should apply the same rules to data objects used as output of activities.

**Example:**
![Example_F5](https://github.com/bptlab/fCM-design-support/wiki/examples/F5.png)

**References:** [[Haarmann et al., 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F6 - Use start events in initial fragments.
**Description:** The designer should use start events to indicate the initial fragments of the process. Only the fragments that can be executed right after process instantiation should have a start event.

**Example:**

**Motivation:** Originally, start events were used for each fragment [Hewelt and Weske, 2016]. However, they do not add any semantics to the process model because a fragment is enabled if the data conditions are fulfilled. Moreover, each fragment, having a start event is an initial fragment being executed at first. It creates the case object. Having a start event for each fragment would mean that only one fragment in the whole process is executed since an initial fragment cannot be executed twice.

**Example:**
![Example_F6](https://github.com/bptlab/fCM-design-support/wiki/examples/F6.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F7 - Do not use end events.
**Description:** The designer should not use BPMN end events in fragments. The process end state is defined via the goal state.

**Motivation:** Although fCM originally had included end events for each fragment [Hewelt and Weske, 2016], they are not used in the current version. This is because the central property of a fragment is the fact that it does not have to be executed to the end.
The process is terminated only because of data objects that are in special states and not because of completed fragments. Therefore, designers should not use end events since they could imply a wrong understanding.

**Example:**
![Example_F7](https://github.com/bptlab/fCM-design-support/wiki/examples/F7.png)

**References:** [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F8 - Use gateways or multiple fragments to model concurrency and decision.
**Description:** The designer should use XOR gateways to represent _automated decisions_ since knowledge workers do not necessarily have to get involved. However, the designer should not use an XOR gateway at the beginning of a fragment. For every decision that requires intervention of knowledge workers, the designer should model additional fragments instead of an XOR gateway. The designer should model a join XOR gateway for each split XOR gateway.

**Motivation:** Guidelines for using gateways can be found in the work of Corradini et al. Due to complexity reasons we only consider the XOR gateway here. This gateway indicates a decision that has to be made while process execution. Because fCM highly depends on knowledge workers' decision but also includes automated decisions it is recommended to distinguish between them. In order to do so, it is recommended to use different fragments to represent a decision by knowledge workers. XOR-gateways should be only used for automated decisions.

**Example:**
![Example_F8](https://github.com/bptlab/fCM-design-support/wiki/examples/F8.png)

**References:** [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F9 - Minimize complexity.
**Description:** The designer should model as precise as possible and keep the fragments as small as possible without compromising optionality.

**References:** [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F10 - Limit the use of text annotations.
**Description:** The designer should limit the use of annotations due to complexity reasons.

**References:** [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)


## F11 - Label notation elements.
**Description:** The designer should label activities with a combination of one verb (present tense) and one object. Data objects should be labeled via a qualified noun and a state in squared brackets. States should be labeled with past participles using active verbs.
In general, the designer should try to use short, simple and unique keywords for labeling.

**Example:**
![Example_F11](https://github.com/bptlab/fCM-design-support/wiki/examples/F11.png)

**References:** [[Corradini et al., 2018]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)

## F12 - Distinguish between control flow and data flow.
**Description:** The designer can use multiple dotted arrows per activity for ingoing/outgoing data flow but only one black arrow to model ingoing/outgoing sequence flow.

**Example:**
![Example_F12](https://github.com/bptlab/fCM-design-support/wiki/examples/F12.png)

**References:** [[Hewelt and Weske, 2016]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references), [[Haarmann, 2020]](https://github.com/bptlab/fCM-design-support/wiki/Fragments#references)



# References
[[Corradini et al., 2018]]() Corradini, F., Ferrari, A., Fornari, F., Gnesi, S., Polini, A., Re, B., & Spagnolo, G. O. (2018). A guidelines framework for understandable  BPMN models. Data & Knowledge Engineering, 113, 129-154.  
[[Haarmann, 2020]](http://ceur-ws.org/Vol-2839/paper1.pdf) Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. target, 1, 1.  
[[Haarmann et al., 2020]](https://arxiv.org/pdf/2012.02245.pdf) Haarmann, S., Montali, M., & Weske, M. (2020). Technical Report: Refining Case Models Using Cardinality Constraints. arXiv preprint arXiv:2012.02245.  
[Hewelt and Weske, 2016] Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In International Conference on Business Process Management (pp. 38-54). Springer, Cham.