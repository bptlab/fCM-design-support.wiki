# F1 - Use fragments to represent a structured part of the process.
**Description:**
The designer should use a fragment to represent a structured part of a process consisting of activities that are always executed in the same order (or are part of a concurrent execution pattern) without any of them being optional.

**References:** [Hewelt and Weske, 2016], [Haarmann, 2020] 

# F2 - Use a subset of BPMN to model fragments.
**Descriptions:** In fragments, the designer should use the following subset of BPMN elements: activities (including types), start and intermediate events (including types), data objects, control flow, XOR gateway, annotations.  

**Example:** 

**References:** [Hewelt and Weske, 2016], [Haarmann, 2020] 

# F3 - Use at least one activity for a fragment.
**Description:** A minimal fragment consists of at least one task.

# F4 - Use data objects to model pre- and postconditions.
**Description:** Whenever possible (and known), the designer should add data pre- and postconditions to activities via data objects and states. There is no separate data precondition for a fragment. It is implicitly given by the precondition of its first activity.

**Example:**

**Motivation:**

**References:** 

# References
[Haarmann, 2020] Haarmann, S. (2020). Fragment-Based Case Management Models: Metamodel, Consistency, and Correctness. target, 1, 1.  
[Hewelt and Weske, 2016] Hewelt, M., & Weske, M. (2016, September). A hybrid approach for flexible case modeling and execution. In International Conference on Business Process Management (pp. 38-54). Springer, Cham.